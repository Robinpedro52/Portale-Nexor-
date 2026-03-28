
QC Inspection Database – Microsoft Access Import Package

Steps to create the Access database:

1. Open Microsoft Access
2. Create a new blank database (e.g., QC_Inspection_System.accdb)

3. Import each CSV file:
   External Data → New Data Source → From File → Text File

4. Import these tables:
   - qc_access_import_package_Inspectors.csv → Inspectors
   - qc_access_import_package_Customers.csv → Customers
   - qc_access_import_package_Factories.csv → Factories
   - qc_access_import_package_InspectionTypes.csv → InspectionTypes
   - qc_access_import_package_Results.csv → Results
   - qc_access_import_package_Inspections.csv → Inspections

5. Suggested primary key:
   Inspections → InspectionID

6. Suggested relationships:
   Inspectors.InspectorName → Inspections.InspectorName
   Customers.CustomerName → Inspections.Customer
   Factories.FactoryName → Inspections.Factory
   InspectionTypes.InspectionType → Inspections.InspectionType
   Results.InspectionResult → Inspections.InspectionResult

You can now build:
• Data entry forms for inspectors
• Reports by customer or factory
• Inspection dashboards
