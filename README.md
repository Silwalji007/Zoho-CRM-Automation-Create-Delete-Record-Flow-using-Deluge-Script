# Zoho-CRM-Automation-Create-Delete-Record-Flow-using-Deluge-Script
Simplified CRM field system for financial services. Converts complex French labels into clear English names for leads, client profiles, compliance, and financial data. Improves usability, consistency, and workflow efficiency for teams.


```
void automation.CreaterecodinleadsAssurancePlacemodulenew(Int id)
{
resp = zoho.crm.getRecordById("Crm_to_Creator",id);
info resp;
// ifnull(resp.getJSON("Name"),"");
Name = ifnull(resp.getJSON("Name"),"");
City = ifnull(resp.getJSON("City"),"");
D2_City = ifnull(resp.getJSON("D2_City"),"");
D2_Zip_Code = ifnull(resp.getJSON("D2_Zip_Code"),"");
Zip_Code = ifnull(resp.getJSON("Zip_Code"),"");
Date_of_Birth = ifnull(resp.getJSON("Date_of_Birth"),"");
Borrower_Count = ifnull(resp.getJSON("Borrower_Count"),"");
Renewal_Date = ifnull(resp.getJSON("Renewal_Date"),"");
Lead_Source = ifnull(resp.getJSON("Lead_Source"),"");
Campaign = ifnull(resp.getJSON("Campaign"),"");
Reason_for_the_loss = ifnull(resp.getJSON("Reason_for_the_loss"),"");
MKG_Mortgage = ifnull(resp.getJSON("MKG_Mortgage"),"");
MKG_Investments = ifnull(resp.getJSON("MKG_Investments"),"");
MKG_Insurance = ifnull(resp.getJSON("MKG_Insurance"),"");
First_Name = ifnull(resp.getJSON("First_Name"),"");
D2_First_Name = ifnull(resp.getJSON("D2_First_Name"),"");
Last_Name = ifnull(resp.getJSON("Last_Name"),"");
D2_Last_Name = ifnull(resp.getJSON("D2_Last_Name"),"");
Email = ifnull(resp.getJSON("Email"),"");
D2_Email = ifnull(resp.getJSON("D2_Email"),"");
Phone = ifnull(resp.getJSON("Phone"),"");
D2_Phone = ifnull(resp.getJSON("D2_Phone"),"");
Street = ifnull(resp.getJSON("Street"),"");
D2_Street = ifnull(resp.getJSON("D2_Street"),"");
Province_State = ifnull(resp.getJSON("Province_State"),"");
D2_Province_State = ifnull(resp.getJSON("D2_Province_State"),"");
Country = ifnull(resp.getJSON("Country"),"");
D2_Country = ifnull(resp.getJSON("D2_Country"),"");
Do_You_Have_a_Second_Home = ifnull(resp.getJSON("Do_You_Have_a_Second_Home"),"");
D2_Do_You_Have_a_Second_Home = ifnull(resp.getJSON("D2_Do_You_Have_a_Second_Home"),"");
Marital_Status = ifnull(resp.getJSON("Marital_Status"),"");
D2_Do_You_Have_Children = ifnull(resp.getJSON("D2_Do_You_Have_Children"),"");
Do_You_Have_Children = ifnull(resp.getJSON("Do_You_Have_Children"),"");
Number_of_Children = ifnull(resp.getJSON("Number_of_Children"),"");
Client_File_Compliance = ifnull(resp.getJSON("Client_File_Compliance"),"");
Notes_Communication_Log = ifnull(resp.getJSON("Notes_Communication_Log"),"");
Fact_Analysis = ifnull(resp.getJSON("Fact_Analysis"),"");
Acknowledgement_Receipt_AF = ifnull(resp.getJSON("Acknowledgement_Receipt_AF"),"");
Disclosure_Client_Agreement = ifnull(resp.getJSON("Disclosure_Client_Agreement"),"");
Signed_Illustration = ifnull(resp.getJSON("Signed_Illustration"),"");
Commission = ifnull(resp.getJSON("Commission"),"");
Proposal_Number = ifnull(resp.getJSON("Proposal_Number"),"");
Receipt_Confirmation = ifnull(resp.getJSON("Receipt_Confirmation"),"");
Disbursement_Date = ifnull(resp.getJSON("Disbursement_Date"),"");
mapp = Map();
mapp.put("Notes_Communication_Log",Notes_Communication_Log);
mapp.put("Fact_Analysis",Fact_Analysis);
mapp.put("Acknowledgement_Receipt_AF",Acknowledgement_Receipt_AF);
mapp.put("Disclosure_Client_Agreement",Disclosure_Client_Agreement);
mapp.put("Signed_Illustration",Signed_Illustration);
mapp.put("Commission",Commission);
mapp.put("Proposal_Number",Proposal_Number);
mapp.put("Receipt_Confirmation",Receipt_Confirmation);
mapp.put("Disbursement_Date",Disbursement_Date);
mapp.put("Name",Name);
mapp.put("Borrower_Count",Borrower_Count);
mapp.put("Renewal_Date",Renewal_Date);
mapp.put("Lead_Source1",Lead_Source);
mapp.put("Campaign",Campaign);
mapp.put("Reason_for_the_loss",Reason_for_the_loss);
mapp.put("MKG_Mortgage",MKG_Mortgage);
mapp.put("MKG_Investments",MKG_Investments);
mapp.put("MKG_Insurance",MKG_Insurance);
mapp.put("First_Name",First_Name);
mapp.put("D2_First_Name",D2_First_Name);
mapp.put("Last_Name",Last_Name);
mapp.put("D2_Last_Name",D2_Last_Name);
mapp.put("Email",Email);
mapp.put("D2_Email",D2_Email);
mapp.put("Phone",Phone);
mapp.put("D2_Phone",D2_Phone);
mapp.put("Street",Street);
mapp.put("D2_Street",D2_Street);
mapp.put("Province_State",Province_State);
mapp.put("D2_Province_State",D2_Province_State);
mapp.put("D2_Country",D2_Country);
mapp.put("Country",Country);
mapp.put("City",City);
mapp.put("D2_Do_You_Have_a_Second_Home",D2_Do_You_Have_a_Second_Home);
mapp.put("Do_You_Have_a_Second_Home",Do_You_Have_a_Second_Home);
mapp.put("Marital_Status",Marital_Status);
mapp.put("Do_You_Have_Children",Do_You_Have_Children);
mapp.put("D2_Do_You_Have_Children",D2_Do_You_Have_Children);
mapp.put("Number_of_Children",Number_of_Children);
mapp.put("Client_File_Compliance",Client_File_Compliance);
mapp.put("D2_Zip_Code",D2_Zip_Code);
mapp.put("D2_City",D2_City);
mapp.put("Zip_Code",Zip_Code);
mapp.put("Date_of_Birth",Date_of_Birth);
// mapp.put("",);
resp1 = zoho.crm.createRecord("Crm_to_Creator_test",mapp);
info resp1;
createid = resp1.getJSON("id");
if(createid != null)
{
	deleteRecordMap = Map();
	deleteRecordMap = {"module":"Crm_to_Creator","id":id};
	deleteResp = zoho.crm.invokeConnector("crm.delete",deleteRecordMap);
	info deleteResp;
}
}
```
