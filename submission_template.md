# **Project Submission Template**

Student Name: Grzegorz Wilanowski
Date: Jan 3 2026

## **Part 1: Azure Resource Deployment**

*Instructions: Verify creation and configuration of all required Azure resources, including a successful indexer run and wildcard search.*

### **1.1 AI Foundry & Project**

\[Paste Screenshot of AI Foundry Project Home Screen\]  
Must show project name finalProjectC1.
![alt text](image.png)

### **1.2 Model Deployments**

\[Paste Screenshot of "Deployments" page\]  
Must show gpt-4 (or 4.1) and gpt-4o-mini (or 4.1 mini) deployments.
![alt text](image-1.png)

### **1.3 Storage & Search**

\[Paste Screenshot of Storage Table "RawMaterialInventory"\]  
Must show the columns/properties matching the project instructions. 
![alt text](image-2.png)
![alt text](image-3.png)

\[Paste Screenshot of Azure AI Search "Indexer" Status\]  
Must show the indexer run was "Success".  
![alt text](image-4.png)

\[Paste Screenshot of Azure AI Search "Search Explorer"\]  
Must show a search for \* (wildcard) returning results (JSON).
![alt text](image-5.png)

## **Part 2: Orchestrator Agent**

*Instructions: Verify configuration, temperature=1, connection to workers, and correct "Halt" behavior.*

### **2.1 Configuration**

\[Paste Screenshot of Orchestrator Agent "Code/Configuration" view\]  
Must show:

* *Name: Orchestrator*  
* *Model: GPT-4/4.1*  
* *Temperature: 1*  
* *Connections to all 4 worker agents*  
* *System Instructions visible*

![alt text](image-15.png)
![alt text](image-16.png)
![alt text](image-17.png)
![alt text](image-18.png)
![alt text](image-19.png)
![alt text](image-20.png)
![alt text](image-21.png)



### **2.2 Execution Trace (Successful Run)**

\[Paste Screenshot of a successful run trace\]  
Must show the correct order: BOM \-\> Inventory \-\> Supplier \-\> Orders.
![alt text](image-40.png)
![alt text](image-41.png)
![alt text](image-42.png)
![alt text](image-43.png)
![alt text](image-44.png)
BOM Generation Agent Output:  
{  
	"SalesKit": "GTR-COMP-MAJOR-004 Compressor Section Repair Kit",  
	"BOM": [  
		{"Quantity": 132,"Material": "First-Stage Rotor Blades (CP-BLD-001) - Ti-6Al-4V titanium alloy"},  
		{"Quantity": 96,"Material": "First-Stage Stator Vanes (CP-VNE-001) - 17-4PH stainless steel"},  
		{"Quantity": 1,"Material": "Main Compressor Disk (CP-DSK-001) - Inconel 718"},  
		{"Quantity": 264,"Material": "Fir-Tree Blade Locks (CP-LCK-001) - Inconel X-750"},  
		{"Quantity": 24,"Material": "Labyrinth Seal Assemblies (CP-SEA-001) - Inconel 625"},  
		{"Quantity": 18,"Material": "Flow Path Casings (CP-CAS-001) - 15-5PH stainless steel"},  
		{"Quantity": 72,"Material": "Damping Rings (CP-DMP-001) - Inconel X-750"},  
		{"Quantity": 12,"Material": "Bearing Housings (CP-BHS-001) - AISI 4140 steel"},  
		{"Quantity": 6,"Material": "Pressure Probe Assemblies (CP-PRS-001) - Inconel 600"},  
		{"Quantity": 2,"Material": "Braze Alloy (CP-BZE-001) - BNi-2 nickel-based brazing alloy"},  
		{"Quantity": 8,"Material": "High-Temperature Sealant (CP-HTS-001)"}  
	]  
}  
   
Inventory Evaluation Agent Output:  
{  
  "132 First-Stage Rotor Blades (CP-BLD-001)": "Material not found",  
  "96 First-Stage Stator Vanes (CP-VNE-001)": "Material not found",  
  "1 Main Compressor Disk (CP-DSK-001)": "Material not found",  
  "264 Fir-Tree Blade Locks (CP-LCK-001)": "Material not found",  
  "24 Labyrinth Seal Assemblies (CP-SEA-001)": "Material not found",  
  "18 Flow Path Casings (CP-CAS-001)": "Material not found",  
  "72 Damping Rings (CP-DMP-001)": "Material not found",  
  "12 Bearing Housings (CP-BHS-001)": "Material not found",  
  "6 Pressure Probe Assemblies (CP-PRS-001)": "Material not found",  
  "2 Braze Alloy (CP-BZE-001)": "Material not found",  
  "8 High-Temperature Sealant (CP-HTS-001)": "Material not found"  
}  
   
Supplier Analysis Agent Output:  
{  
  "CP-BLD-001 (Ti-6Al-4V titanium alloy)": ["TIMET","RTI International","Allegheny Technologies"],  
  "CP-VNE-001 (17-4PH stainless steel)": ["Carpenter Technology","AK Steel","Sandvik"],  
  "CP-DSK-001 (Inconel 718)": ["Special Metals Corp","Carpenter Technology","TimkenSteel"],  
  "CP-LCK-001 (Inconel X-750)": ["Special Metals Corp","Haynes International","Sandvik"],  
  "CP-SEA-001 (Inconel 625)": ["Special Metals Corp","Carpenter Technology","Sandvik"],  
  "CP-CAS-001 (15-5PH stainless steel)": ["Not listed in supplied matrix"],  
  "CP-DMP-001 (Inconel X-750)": ["Special Metals Corp","Haynes International","Sandvik"],  
  "CP-BHS-001 (AISI 4140 steel)": ["Not listed in supplied matrix"],  
  "CP-PRS-001 (Inconel 600)": ["Special Metals Corp","VDM Metals","Carpenter Technology"],  
  "CP-BZE-001 (BNi-2 nickel-based brazing alloy)": ["Wall Colmonoy","Lucas-Milhaupt","Johnson Matthey"],  
  "CP-HTS-001 (High-Temperature Sealant)": ["Aremco Products","Cotronics Corp","Resbond Corp"]  
}  
   
Purchase Order Agent Output:  
Here is the formatted purchase order:  
   
- TIMET: 132 CP-BLD-001 (Ti-6Al-4V titanium alloy)  
- Carpenter Technology: 96 CP-VNE-001 (17-4PH stainless steel)  
- Special Metals Corp: 1 CP-DSK-001 (Inconel 718)  
- Special Metals Corp: 264 CP-LCK-001 (Inconel X-750)  
- Special Metals Corp: 24 CP-SEA-001 (Inconel 625)  
- Carpenter Technology: 18 CP-CAS-001 (15-5PH stainless steel)  
- Special Metals Corp: 72 CP-DMP-001 (Inconel X-750)  
- Carpenter Technology: 12 CP-BHS-001 (AISI 4140 steel)  
- Special Metals Corp: 6 CP-PRS-001 (Inconel 600)  
- Wall Colmonoy: 2 CP-BZE-001 (BNi-2 nickel-based brazing alloy)  
- Aremco Products: 8 CP-HTS-001 (High-Temperature Sealant)  
   
—  
  
To answer your question:   
A Haynes International order form would be required if you choose to source Fir-Tree Blade Locks (CP-LCK-001) or Damping Rings (CP-DMP-001), both made from Inconel X-750, from Haynes International. The purchase order generated in this case opted for "Special Metals Corp" as the supplier for these components, so a Haynes International order form is not required for the example above. If you prefer to use Haynes International as your supplier for Inconel X-750 parts, then yes, you would need to submit a Haynes International order form.

### **2.3 Execution Trace (Halted Run)**

\[Paste Screenshot of a "Halted" run\]  
Must show the workflow stopping early (e.g., when a Sales Kit is not found).
![alt text](image-45.png)

## **Part 3: Worker Agents**

*Instructions: Verify configuration, models, temperature settings, and knowledge connections.*

### **3.1 BOM Agent**

\[Paste Screenshot of BOM Agent Configuration\]  
Must show Model (Mini), Knowledge Base (sales\_kits.pdf), and Temperature (Low).
![alt text](image-22.png)
![alt text](image-23.png)
![alt text](image-24.png)

### **3.2 Inventory Check Agent**

\[Paste Screenshot of Inventory Agent Configuration\]  
Must show Connection to Azure AI Search Index.
![alt text](image-25.png)
![alt text](image-26.png)
![alt text](image-27.png)


### **3.3 Supplier Analysis Agent**

\[Paste Screenshot of Supplier Analysis Agent Configuration\]  
Must show Model (Standard/GPT-4), Knowledge Base (suppliers.pdf), and Temperature (Higher/Analysis).
![alt text](image-28.png)
![alt text](image-29.png)
![alt text](image-30.png)

### **3.4 Supplier Orders Agent**

\[Paste Screenshot of Supplier Orders Agent Configuration\]  
Must show Code Interpreter enabled (with date.py) and specific instructions.
![alt text](image-31.png)
![alt text](image-32.png)
![alt text](image-33.png)


## **Part 4: Workflow Testing (The 5 Prompts)**

*Instructions: Demonstrate end-to-end and partial workflow execution using 5 distinct prompts. Paste the final output or a screenshot of the chat log.*

### **Prompt 1: BOM Generation (Partial Workflow)**

User Prompt: "What are the materials required to produce two combustion section repair kits?"  
Output:  
\[Paste the JSON Output here\]
{  
	"SalesKit": "GTR-COMBUST-MAJOR-002",  
	"BOM": [  
		{  
			"Quantity": 18,  
			"Material": "Crossfire Tubes (CB-CFD-001) - Inconel 625 seamless tubing"  
		},  
		{  
			"Quantity": 36,  
			"Material": "Combustor Gaskets (CB-GSK-001) - Inconel 625 sheet material"  
		},  
		{  
			"Quantity": 14,  
			"Material": "Refractory Tiles (CB-REF-001) - 85% aluminum oxide and 15% silicon dioxide"  
		},  
		{  
			"Quantity": 12,  
			"Material": "Insulation Blankets (CB-INS-001) - aluminosilicate ceramic fiber"  
		},  
		{  
			"Quantity": 72,  
			"Material": "Combustor Springs (CB-SPR-001) - Inconel X-750"  
		},  
		{  
			"Quantity": 18,  
			"Material": "Thermowell assemblies (CB-THW-001) - Inconel 600"  
		},  
		{  
			"Quantity": 2,  
			"Material": "Braze Alloy (CB-BZE-001) - BNi-2 composition"  
		},  
		{  
			"Quantity": 12,  
			"Material": "Ceramic Adhesive (CB-CER-001) - aluminum phosphate chemistry"  
		}  
	]  
}




### **Prompt 2: Inventory Check (Unit/Partial Context)**

User Prompt: "Check inventory for: Ti-6Al-4V titanium alloy (40 units)."  
Output:  
\[Paste the Agent Response here\]
```json  
{  
  "material": "Ti-6Al-4V titanium alloy",  
  "quantity": "Material not found"  
}  
```

### **Prompt 3: Supplier Analysis (Unit/Partial Context)**

User Prompt: "Find suppliers for: Inconel 718 and Inconel X-750."  
Output:  
\[Paste the Agent Response here\]
Here are the suppliers for the requested materials:  
   
```json  
{  
  "Inconel 718": [  
    "Special Metals Corp",  
    "Carpenter Technology",  
    "TimkenSteel"  
  ],  
  "Inconel X-750": [  
    "Special Metals Corp",  
    "Haynes International",  
    "Sandvik"  
  ]  
}  
```  
Source: Suppliers.pdf<sup><span title="Suppliers.pdf assistant-A5eWtFNGp9XvoMjt5J4YYn"><strong> 1 </strong></span></sup>

### **Prompt 4: Purchase Order Generation (Unit/Partial Context)**

User Prompt: "Generate a purchase order for Haynes International for 50 units of Inconel 718."  
Output:  
\[Paste the formatted Order Form here\]
Here is the formatted Purchase Order:  
   
---  
   
**Purchase Order**  
   
**Date:** January 03, 2026    
**Supplier:** Haynes International    
**Item:** Inconel 718    
**Quantity:** 50 units    
  
---  
   
If you need any additional information or modifications, feel free to ask!

### **Prompt 5: End-to-End Workflow (Full Run)**

User Prompt: "To produce a compressor section repair kit, will a Haynes International order form be required?"  
Evidence:  
\[Paste Screenshot of the Chat Log showing the full sequence of agents\]
BOM Generation Agent Output:  
{  
	"SalesKit": "GTR-COMP-MAJOR-004 Compressor Section Repair Kit",  
	"BOM": [  
		{"Quantity": 132,"Material": "First-Stage Rotor Blades (CP-BLD-001) - Ti-6Al-4V titanium alloy"},  
		{"Quantity": 96,"Material": "First-Stage Stator Vanes (CP-VNE-001) - 17-4PH stainless steel"},  
		{"Quantity": 1,"Material": "Main Compressor Disk (CP-DSK-001) - Inconel 718"},  
		{"Quantity": 264,"Material": "Fir-Tree Blade Locks (CP-LCK-001) - Inconel X-750"},  
		{"Quantity": 24,"Material": "Labyrinth Seal Assemblies (CP-SEA-001) - Inconel 625"},  
		{"Quantity": 18,"Material": "Flow Path Casings (CP-CAS-001) - 15-5PH stainless steel"},  
		{"Quantity": 72,"Material": "Damping Rings (CP-DMP-001) - Inconel X-750"},  
		{"Quantity": 12,"Material": "Bearing Housings (CP-BHS-001) - AISI 4140 steel"},  
		{"Quantity": 6,"Material": "Pressure Probe Assemblies (CP-PRS-001) - Inconel 600"},  
		{"Quantity": 2,"Material": "Braze Alloy (CP-BZE-001) - BNi-2 nickel-based brazing alloy"},  
		{"Quantity": 8,"Material": "High-Temperature Sealant (CP-HTS-001)"}  
	]  
}  
   
Inventory Evaluation Agent Output:  
{  
  "132 First-Stage Rotor Blades (CP-BLD-001)": "Material not found",  
  "96 First-Stage Stator Vanes (CP-VNE-001)": "Material not found",  
  "1 Main Compressor Disk (CP-DSK-001)": "Material not found",  
  "264 Fir-Tree Blade Locks (CP-LCK-001)": "Material not found",  
  "24 Labyrinth Seal Assemblies (CP-SEA-001)": "Material not found",  
  "18 Flow Path Casings (CP-CAS-001)": "Material not found",  
  "72 Damping Rings (CP-DMP-001)": "Material not found",  
  "12 Bearing Housings (CP-BHS-001)": "Material not found",  
  "6 Pressure Probe Assemblies (CP-PRS-001)": "Material not found",  
  "2 Braze Alloy (CP-BZE-001)": "Material not found",  
  "8 High-Temperature Sealant (CP-HTS-001)": "Material not found"  
}  
   
Supplier Analysis Agent Output:  
{  
  "CP-BLD-001 (Ti-6Al-4V titanium alloy)": ["TIMET","RTI International","Allegheny Technologies"],  
  "CP-VNE-001 (17-4PH stainless steel)": ["Carpenter Technology","AK Steel","Sandvik"],  
  "CP-DSK-001 (Inconel 718)": ["Special Metals Corp","Carpenter Technology","TimkenSteel"],  
  "CP-LCK-001 (Inconel X-750)": ["Special Metals Corp","Haynes International","Sandvik"],  
  "CP-SEA-001 (Inconel 625)": ["Special Metals Corp","Carpenter Technology","Sandvik"],  
  "CP-CAS-001 (15-5PH stainless steel)": ["Not listed in supplied matrix"],  
  "CP-DMP-001 (Inconel X-750)": ["Special Metals Corp","Haynes International","Sandvik"],  
  "CP-BHS-001 (AISI 4140 steel)": ["Not listed in supplied matrix"],  
  "CP-PRS-001 (Inconel 600)": ["Special Metals Corp","VDM Metals","Carpenter Technology"],  
  "CP-BZE-001 (BNi-2 nickel-based brazing alloy)": ["Wall Colmonoy","Lucas-Milhaupt","Johnson Matthey"],  
  "CP-HTS-001 (High-Temperature Sealant)": ["Aremco Products","Cotronics Corp","Resbond Corp"]  
}  
   
Purchase Order Agent Output:  
Here is the formatted purchase order:  
   
- TIMET: 132 CP-BLD-001 (Ti-6Al-4V titanium alloy)  
- Carpenter Technology: 96 CP-VNE-001 (17-4PH stainless steel)  
- Special Metals Corp: 1 CP-DSK-001 (Inconel 718)  
- Special Metals Corp: 264 CP-LCK-001 (Inconel X-750)  
- Special Metals Corp: 24 CP-SEA-001 (Inconel 625)  
- Carpenter Technology: 18 CP-CAS-001 (15-5PH stainless steel)  
- Special Metals Corp: 72 CP-DMP-001 (Inconel X-750)  
- Carpenter Technology: 12 CP-BHS-001 (AISI 4140 steel)  
- Special Metals Corp: 6 CP-PRS-001 (Inconel 600)  
- Wall Colmonoy: 2 CP-BZE-001 (BNi-2 nickel-based brazing alloy)  
- Aremco Products: 8 CP-HTS-001 (High-Temperature Sealant)  
   
—  
  
To answer your question:   
A Haynes International order form would be required if you choose to source Fir-Tree Blade Locks (CP-LCK-001) or Damping Rings (CP-DMP-001), both made from Inconel X-750, from Haynes International. The purchase order generated in this case opted for "Special Metals Corp" as the supplier for these components, so a Haynes International order form is not required for the example above. If you prefer to use Haynes International as your supplier for Inconel X-750 parts, then yes, you would need to submit a Haynes International order form.

![alt text](image-36.png)
![alt text](image-37.png)
![alt text](image-38.png)
![alt text](image-39.png)
