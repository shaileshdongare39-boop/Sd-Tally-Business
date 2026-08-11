import streamlit as st
import pandas as pd
import os

st.set_page_config(page_title="SD Tally Business", page_icon="ðŸ“Š", layout="centered")

st.title("ðŸ“Š SD Tally Business")
st.caption("Complete Accounting & GST Billing App")

SALES_FILE = "sales_data.csv"
PURCHASE_FILE = "purchase_data.csv"

def load_data(file_path, columns):
    if os.path.exists(file_path):
        return pd.read_csv(file_path)
    return pd.DataFrame(columns=columns)

sales_cols = ["Bill No", "Date", "Customer Name", "Item Name", "Quantity", "Rate", "Taxable Amount", "GST Rate (%)", "CGST", "SGST", "Total Amount"]
purchase_cols = ["Invoice No", "Date", "Supplier Name", "Item Name", "Quantity", "Taxable Amount", "GST Rate (%)", "Total GST Paid", "Total Purchase"]

sales_df = load_data(SALES_FILE, sales_cols)
purchase_df = load_data(PURCHASE_FILE, purchase_cols)

menu = st.sidebar.selectbox("Navigation", ["Sales (Billing)", "Purchase", "Dashboard"])

if menu == "Sales (Billing)":
    st.subheader("âž• Create New Sales Bill")
    with st.form("sales_form", clear_on_submit=True):
        bill_no = f"B{len(sales_df) + 1:03d}"
        date = st.date_input("Date")
        customer_name = st.text_input("Customer Name")
        item_name = st.text_input("Item Name")
        quantity = st.number_input("Quantity", min_value=1, value=1)
        rate = st.number_input("Rate (INR)", min_value=0.0, value=0.0)
        gst_rate = st.selectbox("GST Rate (%)", [18, 12, 5, 0])
        submitted = st.form_submit_button("Save & Generate Bill")
        if submitted and customer_name and item_name:
            taxable = quantity * rate
            cgst = (taxable * (gst_rate / 2)) / 100
            sgst = (taxable * (gst_rate / 2)) / 100
            total = taxable + cgst + sgst
            new_row = {
                "Bill No": bill_no, "Date": str(date), "Customer Name": customer_name,
                "Item Name": item_name, "Quantity": quantity, "Rate": rate,
                "Taxable Amount": taxable, "GST Rate (%)": gst_rate,
                "CGST": cgst, "SGST": sgst, "Total Amount": total
            }
            sales_df = pd.concat([sales_df, pd.DataFrame([new_row])], ignore_index=True)
            sales_df.to_csv(SALES_FILE, index=False)
            st.success(f"Bill {bill_no} Saved Successfully!")
    st.subheader("ðŸ“‹ Recent Sales Bills")
    st.dataframe(sales_df, use_container_width=True)

elif menu == "Purchase":
    st.subheader("âž• Add Purchase Entry")
    with st.form("purchase_form", clear_on_submit=True):
        inv_no = st.text_input("Invoice No")
        date = st.date_input("Date")
        supplier_name = st.text_input("Supplier Name")
        item_name = st.text_input("Item Name")
        quantity = st.number_input("Quantity", min_value=1, value=1)
        taxable = st.number_input("Taxable Amount (INR)", min_value=0.0, value=0.0)
        gst_rate = st.selectbox("GST Rate (%)", [18, 12, 5, 0])
        submitted = st.form_submit_button("Save Purchase")
        if submitted and supplier_name and item_name:
            gst_paid = (taxable * gst_rate) / 100
            total_purchase = taxable + gst_paid
            new_row = {
                "Invoice No": inv_no, "Date": str(date), "Supplier Name": supplier_name,
                "Item Name": item_name, "Quantity": quantity, "Taxable Amount": taxable,
                "GST Rate (%)": gst_rate, "Total GST Paid": gst_paid, "Total Purchase": total_purchase
            }
            purchase_df = pd.concat([purchase_df, pd.DataFrame([new_row])], ignore_index=True)
            purchase_df.to_csv(PURCHASE_FILE, index=False)
            st.success("Purchase Entry Saved Successfully!")
    st.subheader("ðŸ“‹ Recent Purchases")
    st.dataframe(purchase_df, use_container_width=True)

elif menu == "Dashboard":
    st.subheader("ðŸ“ˆ Business Financial Overview")
    total_sales = sales_df["Total Amount"].sum() if not sales_df.empty else 0.0
    total_purchase = purchase_df["Total Purchase"].sum() if not purchase_df.empty else 0.0
    output_gst = (sales_df["CGST"].sum() + sales_df["SGST"].sum()) if not sales_df.empty else 0.0
    input_gst = purchase_df["Total GST Paid"].sum() if not purchase_df.empty else 0.0
    net_gst = output_gst - input_gst
    
    col1, col2 = st.columns(2)
    col1.metric("Total Sales", f"â‚¹{total_sales:,.2f}")
    col2.metric("Total Purchases", f"â‚¹{total_purchase:,.2f}")
    
    col3, col4 = st.columns(2)
    col3.metric("Output GST Collected", f"â‚¹{output_gst:,.2f}")
    col4.metric("Input GST Paid", f"â‚¹{input_gst:,.2f}")
    
    st.metric("Net GST Payable (To Govt)", f"â‚¹{net_gst:,.2f}")
