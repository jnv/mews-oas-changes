# 2026-12-18


## POST /api/connector/v1/proformas/getAll
-  added the optional property 'Proformas/items/DueUtc' to the response with the '200' status
-  added the optional property 'Proformas/items/PurchaseOrderNumber' to the response with the '200' status
-  added the optional property 'Proformas/items/VariableSymbol' to the response with the '200' status
-  added the required property 'Proformas/items/IsSent' to the response with the '200' status



# 2026-12-17


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'FR_267_II_2' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/products/getAll
- :warning: added the new 'FR_267_II_2' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_267_II_2' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/add
- :warning: added the new 'FR_267_II_2' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/getAll
- :warning: added the new 'FR_267_II_2' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/set
- :warning: added the new 'FR_267_II_2' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'FR_267_II_2' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'FR_267_II_2' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'



# 2026-12-15


## POST /api/connector/v1/bills/add
-  added the optional property 'Bills/items/FiscalInformation' to the response with the '200' status


## POST /api/connector/v1/bills/close
-  added the optional property 'Bills/items/FiscalInformation' to the response with the '200' status


## POST /api/connector/v1/bills/getAll
-  added the optional property 'Bills/items/FiscalInformation' to the response with the '200' status


## POST /api/connector/v1/bills/reissue
-  added the optional property 'Bill/allOf[subschema #1: Bill]/FiscalInformation' to the response with the '200' status
-  added the optional property 'CreditNote/allOf[subschema #1: Bill]/FiscalInformation' to the response with the '200' status


## POST /api/connector/v1/bills/update
-  added the optional property 'Bills/items/FiscalInformation' to the response with the '200' status


## POST /api/connector/v1/commands/getAllActive
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/FiscalInformation' to the response with the '200' status


## POST /api/connector/v1/commands/getAllByIds
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/FiscalInformation' to the response with the '200' status


## POST /api/connector/v1/fiscalMachineCommands/getAll
-  added the optional property 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/FiscalInformation' to the response with the '200' status


## POST /api/connector/v1/payouts/getAll
-  added the new optional request property 'States'



# 2026-12-11


## POST /api/connector/v1/orderItems/getAll
-  added the required property 'OrderItems/items/Options/allOf[subschema #1: Order item options]/IncludedInRatePrice' to the response with the '200' status


## POST /api/connector/v1/rules/getAll
-  added the required property 'RuleActions/items/Data/Value/oneOf[subschema #1: Rule action product data]/IsIncludedInRatePrice' to the response with the '200' status



# 2026-12-09


## POST /api/connector/v1/proformas/getAll
-  endpoint added



# 2026-12-08


## POST /api/connector/v1/availabilityBlocks/getRevenue
-  endpoint added



# 2026-12-04


## POST /api/connector/v1/configuration/get
-  added the required property 'Service/allOf[subschema #1: Service]/Data/Value/oneOf[subschema #1: Bookable service data]/DependentRateCalculation' to the response with the '200' status


## POST /api/connector/v1/orderItems/getAll
-  added the optional property 'OrderItems/items/SplitOrderItemId' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the required property 'Services/items/Data/Value/oneOf[subschema #1: Bookable service data]/DependentRateCalculation' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the required property 'Services/items/Data/Value/oneOf[subschema #1: Bookable service data]/DependentRateCalculation' to the response with the '200' status


## POST /api/connector/v1/services/getAll
-  added the required property 'Services/items/Data/Value/oneOf[subschema #1: Bookable service data]/DependentRateCalculation' to the response with the '200' status



# 2026-11-18


## POST /api/connector/v1/sourceAssignments/getAll/2024-09-20
- :warning: added '#/components/schemas/OpaqueCursorLimitation' to the 'Limitation' request property 'allOf' list
- :warning: the 'Cursor' response's property type/format changed from 'string'/'string' to 'string'/'' for status '200'
- :warning: removed '#/components/schemas/Limitation' from the 'Limitation' request property 'allOf' list



# 2026-11-17


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'Boat' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Treehouse' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'Boat' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Treehouse' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/resourceCategories/add
- :warning: added the new 'Boat' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Treehouse' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
-  added the new 'Boat' enum value to the request property 'ResourceCategories/items/Type/allOf[subschema #1: Resource category type]/'
-  added the new 'Treehouse' enum value to the request property 'ResourceCategories/items/Type/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/resourceCategories/getAll
- :warning: added the new 'Boat' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Treehouse' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/resourceCategories/update
- :warning: added the new 'Boat' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Treehouse' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
-  added the new 'Boat' enum value to the request property 'ResourceCategoryUpdates/items/Type/allOf[subschema #1: Resource category type update value]/Value/allOf[subschema #1: Resource category type]/'
-  added the new 'Treehouse' enum value to the request property 'ResourceCategoryUpdates/items/Type/allOf[subschema #1: Resource category type update value]/Value/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/resources/getAll
- :warning: added the new 'Boat' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Treehouse' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/restrictions/clear
-  added the new 'Boat' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Treehouse' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/restrictions/getAll
- :warning: added the new 'Boat' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'Treehouse' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'


## POST /api/connector/v1/restrictions/set
-  added the new 'Boat' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Treehouse' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/rules/getAll
- :warning: added the new 'Boat' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Treehouse' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'



# 2026-11-10


## POST /api/connector/v1/reservations/price
-  added the required property 'ReservationPrices/items/AdditionalExpenses' to the response with the '200' status



# 2026-11-06


## POST /api/connector/v1/companies/add
-  added the optional property 'Companies/items/Options/allOf[subschema #1: Company Options]/PurchaseOrderNumberRequired' to the response with the '200' status


## POST /api/connector/v1/companies/getAll
-  added the optional property 'Companies/items/Options/allOf[subschema #1: Company Options]/PurchaseOrderNumberRequired' to the response with the '200' status


## POST /api/connector/v1/companies/update
-  added the optional property 'Companies/items/Options/allOf[subschema #1: Company Options]/PurchaseOrderNumberRequired' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Companies/items/Options/allOf[subschema #1: Company Options]/PurchaseOrderNumberRequired' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'Companies/items/Options/allOf[subschema #1: Company Options]/PurchaseOrderNumberRequired' to the response with the '200' status


## POST /api/connector/v1/vouchers/getAll
-  added the optional property 'Companies/items/Options/allOf[subschema #1: Company Options]/PurchaseOrderNumberRequired' to the response with the '200' status



# 2026-11-05


## POST /api/connector/v1/balanceTransactions/getAll
-  endpoint added



# 2026-10-21


## POST /api/connector/v1/customerPhotos/getAll
-  endpoint added


## POST /api/connector/v1/customerPhotos/set
-  endpoint added



# 2026-10-14


## POST /api/connector/v1/availabilityBlocks/getAllocation
-  endpoint added


## POST /api/connector/v1/businessSegments/getAll
-  added the optional property 'BusinessSegments/items/ExternalIdentifier' to the response with the '200' status


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'IT_N3_2' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_3' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_6' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_1' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_2' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_3' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_4' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_5' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_6' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_7' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_8' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_9' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N7' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/products/getAll
- :warning: added the new 'IT_N3_2' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_2' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_3' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_3' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_6' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_6' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_1' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_1' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_2' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_2' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_3' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_3' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_4' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_4' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_5' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_5' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_6' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_6' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_7' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_7' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_8' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_8' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_9' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_9' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N7' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N7' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/add
- :warning: added the new 'IT_N3_2' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_3' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_6' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_1' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_2' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_3' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_4' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_5' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_6' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_7' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_8' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_9' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N7' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/getAll
- :warning: added the new 'IT_N3_2' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_3' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_6' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_1' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_2' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_3' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_4' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_5' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_6' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_7' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_8' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_9' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N7' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/set
- :warning: added the new 'IT_N3_2' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_3' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_6' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_1' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_2' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_3' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_4' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_5' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_6' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_7' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_8' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_9' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N7' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'IT_N3_2' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_3' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_6' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_1' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_2' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_3' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_4' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_5' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_6' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_7' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_8' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_9' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N7' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
-  added the optional property 'BusinessSegments/items/ExternalIdentifier' to the response with the '200' status


## POST /api/connector/v1/reservations/update
- :warning: added the new 'IT_N3_2' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_3' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_6' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_1' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_2' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_3' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_4' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_5' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_6' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_7' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_8' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N6_9' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N7' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
-  added the optional property 'BusinessSegments/items/ExternalIdentifier' to the response with the '200' status


## POST /api/connector/v1/rules/getAll
-  added the optional property 'BusinessSegments/items/ExternalIdentifier' to the response with the '200' status



# 2026-10-09


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'IT_N3_1' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/products/getAll
- :warning: added the new 'IT_N3_1' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_1' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/add
- :warning: added the new 'IT_N3_1' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/getAll
- :warning: added the new 'IT_N3_1' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/set
- :warning: added the new 'IT_N3_1' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'IT_N3_1' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'IT_N3_1' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'



# 2026-10-02


## POST /api/connector/v1/payoutTransactions/getAll
-  added '#/components/schemas/BalanceTransactionTypeEnum' to the 'PayoutTransactions/items/Type' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/PayoutTransactionTypeEnum' from the 'PayoutTransactions/items/Type' response property 'allOf' list for the response status '200'
-  the response property 'PayoutTransactions/items/CreatedUtc' became required for the status '200'


## POST /api/connector/v1/payouts/getAll
- :warning: removed the request property 'PayoutProviders'
-  added the new optional request property 'PaymentProviders'
-  added '#/components/schemas/PaymentProviderEnum' to the 'Payouts/items/Provider' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/PayoutProviderEnum' from the 'Payouts/items/Provider' response property 'allOf' list for the response status '200'



# 2026-09-25


## POST /api/connector/v1/accounts/update
-  added the new optional request property 'AccountUpdates/items/Customer/allOf[subschema #1: Customer update parameters]/CustomTitleId'
-  added the optional property 'Accounts/items/Customer/allOf[subschema #1: Customer]/CustomTitleId' to the response with the '200' status


## POST /api/connector/v1/companionships/getAll
-  added the optional property 'Customers/items/CustomTitleId' to the response with the '200' status


## POST /api/connector/v1/customers/add
-  added the new optional request property 'CustomTitleId'
-  added the optional property 'CustomTitleId' to the response with the '200' status


## POST /api/connector/v1/customers/getAll
-  added the optional property 'Customers/items/CustomTitleId' to the response with the '200' status


## POST /api/connector/v1/customers/search
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/CustomTitleId' to the response with the '200' status


## POST /api/connector/v1/customers/update
-  added the new optional request property 'CustomTitleId'
-  added the optional property 'CustomTitleId' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Customers/items/CustomTitleId' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'Customers/items/CustomTitleId' to the response with the '200' status



# 2026-09-18


## POST /api/connector/v1/customTitleGroups/add
-  endpoint added


## POST /api/connector/v1/customTitleGroups/delete
-  endpoint added


## POST /api/connector/v1/customTitleGroups/update
-  endpoint added


## POST /api/connector/v1/customTitles/add
-  endpoint added


## POST /api/connector/v1/customTitles/delete
-  endpoint added


## POST /api/connector/v1/customTitles/update
-  endpoint added


## POST /api/connector/v1/sellLimits/getState
-  endpoint added



# 2026-09-16


## POST /api/connector/v1/billingAutomations/getAll
- :warning: the 'BillingAutomationIds' request property's minItems was increased to '1'
- :warning: the 'CompanyIds' request property's minItems was increased to '1'


## POST /api/connector/v1/bills/reissue
-  endpoint added


## POST /api/connector/v1/customTitleGroups/getAll
-  endpoint added


## POST /api/connector/v1/customTitles/getAll
-  endpoint added


## POST /api/connector/v1/exchangeRates/getAll
- :warning: the 'EnterpriseIds' request property's minItems was increased to '1'
- :warning: the 'Ids' request property's minItems was increased to '1'


## POST /api/connector/v1/orders/add
-  added the non-success response with the status '422'


## POST /api/connector/v1/payments/getAll
-  added the new optional request property 'Recurring'
-  added the required property 'Payments/items/Recurring' to the response with the '200' status


## POST /api/connector/v1/resourceCategoryAssignments/getAll
- :warning: the 'ResourceCategoryAssignmentIds' request property's minItems was increased to '1'
- :warning: the 'ResourceCategoryIds' request property's minItems was increased to '1'


## POST /api/connector/v1/resourceCategoryImageAssignments/getAll
- :warning: the 'ResourceCategoryIds' request property's minItems was increased to '1'
- :warning: the 'ResourceCategoryImageAssignmentIds' request property's minItems was increased to '1'


## POST /api/connector/v1/resourceFeatures/getAll
- :warning: the 'ServiceIds' request property's minItems was increased to '1'


## POST /api/connector/v1/resources/getOccupancyState
- :warning: the 'ResourceCategoryIds' request property's minItems was increased to '1'


## POST /api/connector/v1/restrictions/getAll
- :warning: the 'RestrictionIds' request property's minItems was increased to '1'



# 2026-09-11


## POST /api/connector/v1/payoutTransactions/getAll
-  endpoint added


## POST /api/connector/v1/payouts/getAll
-  endpoint added



# 2026-08-28


## POST /api/connector/v1/messageThreads/add
-  added the new optional request property 'CustomerId'



# 2026-08-26


## POST /api/connector/v1/loyaltyMemberships/add
-  added the optional property 'LoyaltyMemberships/items/DeletedUtc' to the response with the '200' status
-  added the required property 'LoyaltyMemberships/items/ActivityState' to the response with the '200' status


## POST /api/connector/v1/loyaltyMemberships/getAll
-  added the optional property 'LoyaltyMemberships/items/DeletedUtc' to the response with the '200' status
-  added the required property 'LoyaltyMemberships/items/ActivityState' to the response with the '200' status


## POST /api/connector/v1/loyaltyMemberships/update
-  added the optional property 'LoyaltyMemberships/items/DeletedUtc' to the response with the '200' status
-  added the required property 'LoyaltyMemberships/items/ActivityState' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Resources/items/DeletedUtc' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'Resources/items/DeletedUtc' to the response with the '200' status


## POST /api/connector/v1/resources/getAll
-  added the optional property 'Resources/items/DeletedUtc' to the response with the '200' status



# 2026-08-21


## POST /api/connector/v1/accounts/update
-  added the optional property 'Accounts/items/Customer/allOf[subschema #1: Customer]/CustomTitleName' to the response with the '200' status


## POST /api/connector/v1/paymentPolicies/getAll
-  endpoint added


## POST /api/connector/v1/paymentPolicyAssignments/getAll
-  endpoint added


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'Cabin' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Pod' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'SunBed' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'Cabin' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Pod' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'SunBed' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/resourceCategories/add
- :warning: added the new 'Cabin' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Pod' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'SunBed' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
-  added the new 'Cabin' enum value to the request property 'ResourceCategories/items/Type/allOf[subschema #1: Resource category type]/'
-  added the new 'Pod' enum value to the request property 'ResourceCategories/items/Type/allOf[subschema #1: Resource category type]/'
-  added the new 'SunBed' enum value to the request property 'ResourceCategories/items/Type/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/resourceCategories/getAll
- :warning: added the new 'Cabin' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Pod' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'SunBed' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/resourceCategories/update
- :warning: added the new 'Cabin' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Pod' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'SunBed' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
-  added the new 'Cabin' enum value to the request property 'ResourceCategoryUpdates/items/Type/allOf[subschema #1: Resource category type update value]/Value/allOf[subschema #1: Resource category type]/'
-  added the new 'Pod' enum value to the request property 'ResourceCategoryUpdates/items/Type/allOf[subschema #1: Resource category type update value]/Value/allOf[subschema #1: Resource category type]/'
-  added the new 'SunBed' enum value to the request property 'ResourceCategoryUpdates/items/Type/allOf[subschema #1: Resource category type update value]/Value/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/resources/getAll
- :warning: added the new 'Cabin' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Pod' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'SunBed' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/restrictions/clear
-  added the new 'Cabin' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Pod' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'SunBed' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/restrictions/getAll
- :warning: added the new 'Cabin' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'Pod' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'SunBed' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'


## POST /api/connector/v1/restrictions/set
-  added the new 'Cabin' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Pod' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'SunBed' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/rules/getAll
- :warning: added the new 'Cabin' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Pod' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'SunBed' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'



# 2026-08-19


## POST /api/connector/v1/companionships/getAll
-  added the optional property 'Customers/items/CustomTitleName' to the response with the '200' status


## POST /api/connector/v1/customers/add
-  added the optional property 'CustomTitleName' to the response with the '200' status


## POST /api/connector/v1/customers/getAll
-  added the optional property 'Customers/items/CustomTitleName' to the response with the '200' status


## POST /api/connector/v1/customers/search
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/CustomTitleName' to the response with the '200' status


## POST /api/connector/v1/customers/update
-  added the optional property 'CustomTitleName' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Customers/items/CustomTitleName' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'Customers/items/CustomTitleName' to the response with the '200' status



# 2026-08-14


## POST /api/connector/v1/payments/getAll
-  added the optional property 'Payments/items/Data/allOf[subschema #1: Payment data]/Alternative/allOf[subschema #1: Alternative payment data]/Transaction' to the response with the '200' status



# 2026-08-12


## POST /api/connector/v1/billingAutomations/add
- :warning: added the new 'PrepaidOrVcc' enum value to the 'BillingAutomations/items/Prepayment/allOf[subschema #1: Billing automation prepayment type]/' response property for the response status '200'
-  added the new 'PrepaidOrVcc' enum value to the request property 'BillingAutomations/items/Prepayment/allOf[subschema #1: Billing automation prepayment type]/'


## POST /api/connector/v1/billingAutomations/getAll
- :warning: added the new 'PrepaidOrVcc' enum value to the 'BillingAutomations/items/Prepayment/allOf[subschema #1: Billing automation prepayment type]/' response property for the response status '200'


## POST /api/connector/v1/billingAutomations/update
- :warning: added the new 'PrepaidOrVcc' enum value to the 'BillingAutomations/items/Prepayment/allOf[subschema #1: Billing automation prepayment type]/' response property for the response status '200'
-  added the new 'PrepaidOrVcc' enum value to the request property 'BillingAutomationUpdates/items/Prepayment/allOf[subschema #1: Billing automation prepayment type update value]/Value/allOf[subschema #1: Billing automation prepayment type]/'


## POST /api/connector/v1/cancellationPolicies/add
-  added the required property 'CancellationPolicies/items/IsPortfolioManaged' to the response with the '200' status


## POST /api/connector/v1/cancellationPolicies/getAll/2026-07-31
-  endpoint added


## POST /api/connector/v1/cancellationPolicies/update
-  added the required property 'CancellationPolicies/items/IsPortfolioManaged' to the response with the '200' status


## POST /api/connector/v1/rates/add
-  added the new optional request property 'Rates/items/Pricing/allOf[subschema #1: Rate add pricing data parameters]/DependentRatePricing/allOf[subschema #1: Dependent rate pricing parameters]/TaxCodes'


## POST /api/connector/v1/rates/set
-  added the new optional request property 'Rates/items/Pricing/allOf[subschema #1: Rate set pricing data parameters]/DependentRatePricing/allOf[subschema #1: Dependent rate set pricing parameters]/TaxCodes'


## POST /api/connector/v1/reservations/generateGuestPortalLinks
-  endpoint added



# 2026-08-05


## POST /api/connector/v1/cancellationPolicies/add
-  endpoint added


## POST /api/connector/v1/cancellationPolicies/delete
-  endpoint added


## POST /api/connector/v1/cancellationPolicies/update
-  endpoint added


## POST /api/connector/v1/identityDocuments/add
-  the request property 'IdentityDocuments/items/IsVerified' became nullable



# 2026-07-31


## POST /api/connector/v1/payments/addCreditCard
-  endpoint deprecated



# 2026-07-29


## POST /api/connector/v1/customers/getRelationships
-  added the new optional request property 'UpdatedUtc'
-  added the required property 'CustomerRelationships/items/UpdatedUtc' to the response with the '200' status


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'FR_261_7' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_262_00_BIS' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_293_B' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/products/getAll
- :warning: added the new 'FR_261_7' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_261_7' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_262_00_BIS' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_262_00_BIS' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_293_B' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_293_B' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/add
- :warning: added the new 'FR_261_7' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_262_00_BIS' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_293_B' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/getAll
- :warning: added the new 'FR_261_7' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_262_00_BIS' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_293_B' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/set
- :warning: added the new 'FR_261_7' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_262_00_BIS' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_293_B' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'FR_261_7' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_262_00_BIS' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_293_B' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'FR_261_7' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_262_00_BIS' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'FR_293_B' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'



# 2026-07-17


## POST /api/connector/v1/identityDocuments/add
-  added the new optional request property 'IdentityDocuments/items/IsVerified'
-  added the required property 'IdentityDocuments/items/IsVerified' to the response with the '200' status


## POST /api/connector/v1/identityDocuments/getAll
-  added the required property 'IdentityDocuments/items/IsVerified' to the response with the '200' status


## POST /api/connector/v1/identityDocuments/update
-  added the new optional request property 'IdentityDocuments/items/IsVerified'
-  added the required property 'IdentityDocuments/items/IsVerified' to the response with the '200' status



# 2026-07-10


## POST /api/connector/v1/counters/getAll
- :warning: added the new 'PaymentSplitBillCounter' enum value to the 'BillCounters/items/Type' response property for the response status '200'
- :warning: added the new 'PaymentSplitBillCounter' enum value to the 'BillPreviewCounters/items/Type' response property for the response status '200'
- :warning: added the new 'PaymentSplitBillCounter' enum value to the 'Counters/items/Type' response property for the response status '200'
- :warning: added the new 'PaymentSplitBillCounter' enum value to the 'ProformaCounters/items/Type' response property for the response status '200'
- :warning: added the new 'PaymentSplitBillCounter' enum value to the 'RegistrationCardCounters/items/Type' response property for the response status '200'
- :warning: added the new 'PaymentSplitBillCounter' enum value to the 'ServiceOrderCounters/items/Type' response property for the response status '200'
-  added the new 'PaymentSplitBillCounter' enum value to the request property 'Type/anyOf[subschema #1: Counter type discriminator]/'



# 2026-07-01


## POST /api/connector/v1/resourceCategories/add
-  endpoint added


## POST /api/connector/v1/resourceCategories/delete
-  endpoint added


## POST /api/connector/v1/resourceCategories/update
-  endpoint added



# 2026-06-24


## POST /api/connector/v1/cashierTransactions/getAll
-  added the optional property 'CashierTransactions/items/Type' to the response with the '200' status


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'IT_N2_1' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_4' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/products/getAll
- :warning: added the new 'IT_N2_1' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N2_1' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_4' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_4' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/add
- :warning: added the new 'IT_N2_1' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_4' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/getAll
- :warning: added the new 'IT_N2_1' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_4' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/set
- :warning: added '#/components/schemas/DependentRateSetPricingParameters' to the 'Rates/items/Pricing/allOf[subschema #1: Rate set pricing data parameters]/DependentRatePricing' request property 'allOf' list
- :warning: removed '#/components/schemas/DependentRatePricingParameters' from the 'Rates/items/Pricing/allOf[subschema #1: Rate set pricing data parameters]/DependentRatePricing' request property 'allOf' list
- :warning: added the new 'IT_N2_1' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_4' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'IT_N2_1' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_4' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'IT_N2_1' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'IT_N3_4' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'



# 2026-06-09


## POST /api/connector/v1/availabilityBlocks/add
- :warning: added the new required request property 'AvailabilityBlocks/items/TemplateRateId'
-  the request property 'AvailabilityBlocks/items/RateId' became nullable
-  the request property 'AvailabilityBlocks/items/RateId' became optional



# 2026-06-02


## POST /api/connector/v1/products/getAll
-  added the required property 'CustomerProducts/items/Options/allOf[subschema #1: Product options]/ExcludePriceFromOffer' to the response with the '200' status
-  added the required property 'Products/items/Options/allOf[subschema #1: Product options]/ExcludePriceFromOffer' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the required property 'Products/items/Options/allOf[subschema #1: Product options]/ExcludePriceFromOffer' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the required property 'Products/items/Options/allOf[subschema #1: Product options]/ExcludePriceFromOffer' to the response with the '200' status



# 2026-05-26


## POST /api/connector/v1/reservations/update
- :warning: removed the request property 'CheckOverbooking'
- :warning: removed the request property 'CheckRateApplicability'



# 2026-05-21


## POST /api/connector/v1/paymentPlans/add
- :warning: api path removed without deprecation



# 2026-04-30


## POST /api/connector/v1/billingAutomationPaymentPlans/add
-  endpoint added



# 2026-04-23


## POST /api/connector/v1/accounts/update
-  added the new optional request property 'AccountUpdates/items/Customer/allOf[subschema #1: Customer update parameters]/Classifications/allOf[subschema #1: Customer update classifications]/Blocklist'
-  added the optional property 'Accounts/items/Customer/allOf[subschema #1: Customer]/Classifications/allOf[subschema #1: Customer classifications]/Blocklist' to the response with the '200' status


## POST /api/connector/v1/companionships/getAll
- :warning: added the new 'Blocklist' enum value to the 'Customers/items/Classifications/items/' response property for the response status '200'
-  removed the 'None' enum value from the 'Customers/items/Classifications/items/' response property for the response status '200'


## POST /api/connector/v1/customers/add
- :warning: added the new 'Blocklist' enum value to the 'Classifications/items/' response property for the response status '200'
-  added the new 'Blocklist' enum value to the request property 'Classifications/items/'
-  removed the 'None' enum value from the 'Classifications/items/' response property for the response status '200'


## POST /api/connector/v1/customers/getAll
- :warning: added the new 'Blocklist' enum value to the 'Customers/items/Classifications/items/' response property for the response status '200'
-  removed the 'None' enum value from the 'Customers/items/Classifications/items/' response property for the response status '200'


## POST /api/connector/v1/customers/getRelationships
-  endpoint added


## POST /api/connector/v1/customers/search
- :warning: added the new 'Blocklist' enum value to the 'Customers/items/Customer/allOf[subschema #1: Customer]/Classifications/items/' response property for the response status '200'
-  removed the 'None' enum value from the 'Customers/items/Customer/allOf[subschema #1: Customer]/Classifications/items/' response property for the response status '200'


## POST /api/connector/v1/customers/update
- :warning: added the new 'Blocklist' enum value to the 'Classifications/items/' response property for the response status '200'
-  added the new 'Blocklist' enum value to the request property 'Classifications/items/'
-  removed the 'None' enum value from the 'Classifications/items/' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'Blocklist' enum value to the 'Customers/items/Classifications/items/' response property for the response status '200'
-  removed the 'None' enum value from the 'Customers/items/Classifications/items/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'Blocklist' enum value to the 'Customers/items/Classifications/items/' response property for the response status '200'
-  removed the 'None' enum value from the 'Customers/items/Classifications/items/' response property for the response status '200'



# 2026-04-18


## POST /api/connector/v1/configuration/get
-  added the optional property 'Enterprise/allOf[subschema #1: Enterprise]/ShortName' to the response with the '200' status


## POST /api/connector/v1/enterprises/getAll
-  added the optional property 'Enterprises/items/ShortName' to the response with the '200' status


## POST /api/connector/v1/exports/add
- :warning: the request property 'Filters/allOf[subschema #1: Export data filters]/LedgerEntryFilters/allOf[subschema #1: ExportLedgerEntryDataFilters -> subschema #1: Export ledger entry data filters]/Posting' became not nullable
- :warning: the request property 'Filters/allOf[subschema #1: Export data filters]/LedgerEntryFilters/allOf[subschema #1: ExportLedgerEntryDataFilters -> subschema #1: Export ledger entry data filters]/Posting' became required
-  the response property 'Export/allOf[subschema #1: Export]/Filters/allOf[subschema #1: Export data filters]/LedgerEntryFilters/allOf[subschema #1: ExportLedgerEntryDataFilters -> subschema #1: Export ledger entry data filters]/Posting' became required for the status '200'


## POST /api/connector/v1/exports/getAll
-  the response property 'Exports/items/Filters/allOf[subschema #1: Export data filters]/LedgerEntryFilters/allOf[subschema #1: ExportLedgerEntryDataFilters -> subschema #1: Export ledger entry data filters]/Posting' became required for the status '200'



# 2026-04-16


## POST /api/connector/v1/exports/add
-  added the new optional request property 'Filters/allOf[subschema #1: Export data filters]/LedgerEntryFilters'
-  added the optional property 'Export/allOf[subschema #1: Export]/Filters/allOf[subschema #1: Export data filters]/LedgerEntryFilters' to the response with the '200' status


## POST /api/connector/v1/exports/getAll
-  added the optional property 'Exports/items/Filters/allOf[subschema #1: Export data filters]/LedgerEntryFilters' to the response with the '200' status



# 2026-04-15


## POST /api/connector/v1/reservations/add
-  added the new optional request property 'Reservations/items/AssignedResourceId'
-  added the new optional request property 'Reservations/items/AssignedResourceLocked'


## POST /api/connector/v1/reservations/price
-  added the new optional request property 'Reservations/items/AssignedResourceId'
-  added the new optional request property 'Reservations/items/AssignedResourceLocked'



# 2026-04-10


## POST /api/connector/v1/configuration/get
- :warning: added the new 'EmailClosedBillsAfterCheckout' enum value to the 'Enterprise/allOf[subschema #1: Enterprise]/AccountingConfiguration/allOf[subschema #1: Accounting configuration]/Options/items/' response property for the response status '200'



# 2026-03-31


## POST /api/connector/v1/payments/getAll
- :warning: added the new 'Alternative' enum value to the 'Payments/items/Data/allOf[subschema #1: Payment data]/Discriminator/allOf[subschema #1: Payment data discriminator]/' response property for the response status '200'
-  added the optional property 'Payments/items/Data/allOf[subschema #1: Payment data]/Alternative' to the response with the '200' status



# 2026-03-26


## POST /api/connector/v1/paymentRequests/add
-  added the new optional request property 'PaymentRequests/items/BillId'


## POST /api/connector/v1/payments/getAll
-  added the optional property 'Payments/items/PaymentRequestId' to the response with the '200' status



# 2026-03-24


## POST /api/connector/v1/billingAutomations/add
-  added the required property 'BillingAutomations/items/CreatorProfileId' to the response with the '200' status
-  added the required property 'BillingAutomations/items/UpdatedUtc' to the response with the '200' status
-  added the required property 'BillingAutomations/items/UpdaterProfileId' to the response with the '200' status


## POST /api/connector/v1/billingAutomations/getAll
-  added the required property 'BillingAutomations/items/CreatorProfileId' to the response with the '200' status
-  added the required property 'BillingAutomations/items/UpdatedUtc' to the response with the '200' status
-  added the required property 'BillingAutomations/items/UpdaterProfileId' to the response with the '200' status


## POST /api/connector/v1/billingAutomations/update
-  added the required property 'BillingAutomations/items/CreatorProfileId' to the response with the '200' status
-  added the required property 'BillingAutomations/items/UpdatedUtc' to the response with the '200' status
-  added the required property 'BillingAutomations/items/UpdaterProfileId' to the response with the '200' status



# 2026-03-12


## POST /api/connector/v1/accounts/update
-  added the new optional request property 'AccountUpdates/items/Customer/allOf[subschema #1: Customer update parameters]/LegalEntityIdentifiers/allOf[subschema #1: Customer update legal entity identifiers]/ItLotteryCode'
-  added the optional property 'Accounts/items/Customer/allOf[subschema #1: Customer]/LegalEntityIdentifiers/allOf[subschema #1: Customer legal identifiers]/ItLotteryCode' to the response with the '200' status


## POST /api/connector/v1/companionships/getAll
-  added the optional property 'Customers/items/ItalianLotteryCode' to the response with the '200' status


## POST /api/connector/v1/customers/add
-  added the new optional request property 'ItalianLotteryCode'
-  added the optional property 'ItalianLotteryCode' to the response with the '200' status


## POST /api/connector/v1/customers/getAll
-  added the optional property 'Customers/items/ItalianLotteryCode' to the response with the '200' status


## POST /api/connector/v1/customers/search
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/ItalianLotteryCode' to the response with the '200' status


## POST /api/connector/v1/customers/update
-  added the new optional request property 'ItalianLotteryCode'
-  added the optional property 'ItalianLotteryCode' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Customers/items/ItalianLotteryCode' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'Customers/items/ItalianLotteryCode' to the response with the '200' status



# 2026-03-10


## POST /api/connector/v1/companionships/getAll
-  added the optional property 'Customers/items/BirthCountryCode' to the response with the '200' status
-  added the optional property 'Customers/items/BirthCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/customers/add
-  added the new optional request property 'BirthCountryCode'
-  added the new optional request property 'BirthCountrySubdivisionCode'
-  added the optional property 'BirthCountryCode' to the response with the '200' status
-  added the optional property 'BirthCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/customers/getAll
-  added the optional property 'Customers/items/BirthCountryCode' to the response with the '200' status
-  added the optional property 'Customers/items/BirthCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/customers/search
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/BirthCountryCode' to the response with the '200' status
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/BirthCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/customers/update
-  added the new optional request property 'BirthCountryCode'
-  added the new optional request property 'BirthCountrySubdivisionCode'
-  added the optional property 'BirthCountryCode' to the response with the '200' status
-  added the optional property 'BirthCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Customers/items/BirthCountryCode' to the response with the '200' status
-  added the optional property 'Customers/items/BirthCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'Customers/items/BirthCountryCode' to the response with the '200' status
-  added the optional property 'Customers/items/BirthCountrySubdivisionCode' to the response with the '200' status



# 2026-02-28


## POST /api/connector/v1/paymentMethodRequests/add
-  endpoint added


## POST /api/connector/v1/tasks/close
-  endpoint added



# 2026-02-26


## POST /api/connector/v1/services/getAvailability/2024-01-22
-  added the new 'HouseUse' enum value to the request property 'Metrics/items/'
-  added the optional property 'ResourceCategoryAvailabilities/items/Metrics/HouseUse' to the response with the '200' status



# 2026-02-12


## POST /api/connector/v1/restrictions/add
-  api path removed with deprecation


## POST /api/connector/v1/restrictions/delete
-  api path removed with deprecation



# 2026-01-20


## POST /api/connector/v1/availabilityBlocks/getAll
- :warning: added the new 'CommanderRoomingList' enum value to the 'ServiceOrders/items/Origin' response property for the response status '200'


## POST /api/connector/v1/companionships/getAll
- :warning: added the new 'CommanderRoomingList' enum value to the 'Reservations/items/Origin' response property for the response status '200'


## POST /api/connector/v1/customers/search
- :warning: added the new 'CommanderRoomingList' enum value to the 'Customers/items/Reservation/allOf[subschema #1: Reservation (ver 2017-04-12)]/Origin' response property for the response status '200'


## POST /api/connector/v1/productServiceOrders/getAll
- :warning: added the new 'RoomingList' enum value to the 'ProductServiceOrders/items/CommanderOrigin/allOf[subschema #1: Commander origin]/' response property for the response status '200'


## POST /api/connector/v1/reservations/add
- :warning: added the new 'CommanderRoomingList' enum value to the 'Reservations/items/Reservation/allOf[subschema #1: Reservation (ver 2017-04-12)]/Origin' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'CommanderRoomingList' enum value to the 'Reservations/items/Origin' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll/2023-06-06
- :warning: added the new 'RoomingList' enum value to the 'Reservations/items/CommanderOrigin/allOf[subschema #1: Commander origin]/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'CommanderRoomingList' enum value to the 'Reservations/items/Origin' response property for the response status '200'



# 2026-01-14


## POST /api/connector/v1/paymentRequests/add
-  added the new optional request property 'SendPaymentRequestEmails'



# 2025-11-21


## POST /api/connector/v1/availabilityBlocks/add
-  added the optional property 'AvailabilityBlocks/items/CanceledUtc' to the response with the '200' status
-  added the optional property 'AvailabilityBlocks/items/CancellationReason' to the response with the '200' status
-  added the optional property 'AvailabilityBlocks/items/CancellationReasonDetail' to the response with the '200' status


## POST /api/connector/v1/availabilityBlocks/getAll
-  added the optional property 'AvailabilityBlocks/items/CanceledUtc' to the response with the '200' status
-  added the optional property 'AvailabilityBlocks/items/CancellationReason' to the response with the '200' status
-  added the optional property 'AvailabilityBlocks/items/CancellationReasonDetail' to the response with the '200' status


## POST /api/connector/v1/availabilityBlocks/update
-  added the optional property 'AvailabilityBlocks/items/CanceledUtc' to the response with the '200' status
-  added the optional property 'AvailabilityBlocks/items/CancellationReason' to the response with the '200' status
-  added the optional property 'AvailabilityBlocks/items/CancellationReasonDetail' to the response with the '200' status



# 2025-11-20


## POST /api/connector/v1/configuration/get
- :warning: added the new 'SplitVatByClassificationOnBill' enum value to the 'Enterprise/allOf[subschema #1: Enterprise]/AccountingConfiguration/allOf[subschema #1: Accounting configuration]/Options/items/' response property for the response status '200'



# 2025-11-14


## POST /api/connector/v1/companies/add
- :warning: removed the required property 'Companies/items/DebtorNumber' from the response with the '200' status


## POST /api/connector/v1/companies/getAll
- :warning: the request property 'Limitation' became not nullable
- :warning: the request property 'Limitation' became required
- :warning: removed the required property 'Companies/items/DebtorNumber' from the response with the '200' status


## POST /api/connector/v1/companies/update
- :warning: removed the required property 'Companies/items/DebtorNumber' from the response with the '200' status


## POST /api/connector/v1/identityDocuments/add
-  added the new optional request property 'IdentityDocuments/items/IssuingCountrySubdivisionCode'
-  added the optional property 'IdentityDocuments/items/IssuingCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/identityDocuments/getAll
-  added the optional property 'IdentityDocuments/items/IssuingCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/identityDocuments/update
-  added the new optional request property 'IdentityDocuments/items/IssuingCountrySubdivisionCode'
-  added the optional property 'IdentityDocuments/items/IssuingCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
- :warning: removed the required property 'Companies/items/DebtorNumber' from the response with the '200' status


## POST /api/connector/v1/reservations/update
- :warning: removed the required property 'Companies/items/DebtorNumber' from the response with the '200' status


## POST /api/connector/v1/vouchers/getAll
- :warning: removed the required property 'Companies/items/DebtorNumber' from the response with the '200' status



# 2025-11-11


## POST /api/connector/v1/companionships/getAll
-  added the optional property 'Customers/items/DriversLicense/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/IdentityCard/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Passport/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Visa/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/customers/add
-  added the new optional request property 'DriversLicense/allOf[subschema #1: Identity document parameters]/IssuingCountrySubdivisionCode'
-  added the new optional request property 'IdentityCard/allOf[subschema #1: Identity document parameters]/IssuingCountrySubdivisionCode'
-  added the new optional request property 'Passport/allOf[subschema #1: Identity document parameters]/IssuingCountrySubdivisionCode'
-  added the new optional request property 'PreferredLanguageCode'
-  added the new optional request property 'Visa/allOf[subschema #1: Identity document parameters]/IssuingCountrySubdivisionCode'
-  added the optional property 'DriversLicense/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'IdentityCard/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Passport/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Visa/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/customers/getAll
-  added the optional property 'Customers/items/DriversLicense/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/IdentityCard/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Passport/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Visa/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Documents/items/IssuingCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/customers/search
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/DriversLicense/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/IdentityCard/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/Passport/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/Visa/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Documents/items/IssuingCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/customers/update
-  added the new optional request property 'DriversLicense/allOf[subschema #1: Identity document parameters]/IssuingCountrySubdivisionCode'
-  added the new optional request property 'IdentityCard/allOf[subschema #1: Identity document parameters]/IssuingCountrySubdivisionCode'
-  added the new optional request property 'Passport/allOf[subschema #1: Identity document parameters]/IssuingCountrySubdivisionCode'
-  added the new optional request property 'PreferredLanguageCode'
-  added the new optional request property 'Visa/allOf[subschema #1: Identity document parameters]/IssuingCountrySubdivisionCode'
-  added the optional property 'DriversLicense/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'IdentityCard/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Passport/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Visa/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Customers/items/DriversLicense/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/IdentityCard/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Passport/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Visa/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'Customers/items/DriversLicense/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/IdentityCard/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Passport/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status
-  added the optional property 'Customers/items/Visa/allOf[subschema #1: Identity document]/IssuingCountrySubdivisionCode' to the response with the '200' status



# 2025-11-07


## POST /api/connector/v1/companies/add
-  added the required property 'Companies/items/DebtorNumber' to the response with the '200' status


## POST /api/connector/v1/companies/getAll
-  added the required property 'Companies/items/DebtorNumber' to the response with the '200' status


## POST /api/connector/v1/companies/update
-  added the required property 'Companies/items/DebtorNumber' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the required property 'Companies/items/DebtorNumber' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the required property 'Companies/items/DebtorNumber' to the response with the '200' status


## POST /api/connector/v1/vouchers/add
-  added the required property 'Vouchers/items/EnterpriseId' to the response with the '200' status


## POST /api/connector/v1/vouchers/getAll
-  added the required property 'Companies/items/DebtorNumber' to the response with the '200' status
-  added the required property 'Vouchers/items/EnterpriseId' to the response with the '200' status


## POST /api/connector/v1/vouchers/update
-  added the required property 'Vouchers/items/EnterpriseId' to the response with the '200' status



# 2025-11-05


## POST /api/connector/v1/sourceAssignments/getAll/2024-09-20
-  added the new optional request property 'UpdatedUtc'



# 2025-10-31


## POST /api/connector/v1/fiscalMachineCommands/getAll
-  added the required property 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/AccountType' to the response with the '200' status



# 2025-10-22


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'Unknown' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/products/getAll
- :warning: added the new 'Unknown' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'Unknown' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/add
- :warning: added the new 'Unknown' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/getAll
- :warning: added the new 'Unknown' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/set
- :warning: added the new 'Unknown' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'Unknown' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'Unknown' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'



# 2025-10-02


## POST /api/connector/v1/configuration/get
-  added the required property 'Enterprise/allOf[subschema #1: Enterprise]/AccountingConfiguration/allOf[subschema #1: Accounting configuration]/Options' to the response with the '200' status



# 2025-09-25


## POST /api/connector/v1/bills/getAll
- :warning: added '#/components/schemas/BillStateEnum' to the 'State' request property 'allOf' list
- :warning: removed '#/components/schemas/BillState' from the 'State' request property 'anyOf' list
-  added the new optional request property 'IssuedUtc'
-  added the new optional request property 'Type'


## POST /api/connector/v1/rules/getAll
- :warning: the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/BusinessSegmentId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/Origin/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateGroupId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryType/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/TravelAgencyId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'Add' enum value to the 'RuleActions/items/Data/Value/oneOf[subschema #1: RuleActionProductData -> subschema #1: Rule action product data]/ActionType' response property for the response status '200'
- :warning: added the new 'Delete' enum value to the 'RuleActions/items/Data/Value/oneOf[subschema #1: RuleActionProductData -> subschema #1: Rule action product data]/ActionType' response property for the response status '200'
- :warning: added the new 'Equals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/BusinessSegmentId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'Equals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/Origin/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'Equals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateGroupId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'Equals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'Equals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'Equals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryType/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'Equals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/TravelAgencyId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'NotEquals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/BusinessSegmentId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'NotEquals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/Origin/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'NotEquals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateGroupId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'NotEquals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'NotEquals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'NotEquals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryType/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
- :warning: added the new 'NotEquals' enum value to the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/TravelAgencyId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property for the response status '200'
-  the request property 'Extent/allOf[subschema #1: RuleExtent -> subschema #1: Rule extent]/BusinessSegments' became nullable
-  the request property 'Extent/allOf[subschema #1: RuleExtent -> subschema #1: Rule extent]/RateGroups' became nullable
-  the request property 'Extent/allOf[subschema #1: RuleExtent -> subschema #1: Rule extent]/Rates' became nullable
-  the request property 'Extent/allOf[subschema #1: RuleExtent -> subschema #1: Rule extent]/ResourceCategories' became nullable
-  the request property 'Extent/allOf[subschema #1: RuleExtent -> subschema #1: Rule extent]/RuleActions' became nullable
-  removed '#/components/schemas/RuleConditionType' from the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/BusinessSegmentId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/RuleConditionType' from the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/Origin/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/RuleConditionType' from the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateGroupId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/RuleConditionType' from the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/RuleConditionType' from the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/RuleConditionType' from the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryType/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/RuleConditionType' from the 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/TravelAgencyId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' response property 'anyOf' list for the response status '200'
-  the response property 'RuleActions/items/Data/Value/oneOf[subschema #1: RuleActionProductData -> subschema #1: Rule action product data]/ActionType' became required for the status '200'
-  the response property 'RuleActions/items/Data/Value/oneOf[subschema #1: RuleActionProductData -> subschema #1: Rule action product data]/ProductId' became required for the status '200'
-  the response property 'RuleActions/items/Id' became required for the status '200'
-  the response property 'RuleActions/items/RuleId' became required for the status '200'
-  the response property 'Rules' became required for the status '200'
-  the response property 'Rules/items/Conditions' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/BusinessSegmentId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/BusinessSegmentId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/Value' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/Origin/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/Origin/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/Value' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateGroupId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateGroupId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/Value' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/RateId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/Value' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/Value' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryType/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/ResourceCategoryType/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/Value' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/TravelAgencyId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/ConditionType' became required for the status '200'
-  the response property 'Rules/items/Conditions/allOf[subschema #1: RuleConditions -> subschema #1: Rule conditions]/TravelAgencyId/allOf[subschema #1: RuleCondition -> subschema #1: Rule condition]/Value' became required for the status '200'


## POST /api/connector/v1/sourceAssignments/getAll/2024-09-20
-  added the required property 'SourceAssignments/items/UpdatedUtc' to the response with the '200' status



# 2025-09-24


## POST /api/connector/v1/routingRules/add
- :warning: removed '#/components/schemas/RoutingRuleRouteType' from the 'RoutingRules/items/AssignmentTargetType' request property 'anyOf' list
- :warning: removed the optional property 'Cursor' from the response with the '200' status
-  added '#/components/schemas/RoutingRuleAssignmentTargetType' to the 'RoutingRules/items/AssignmentTargetType' request property 'anyOf' list
-  the response property 'RoutingRules/items/ServiceId' became required for the status '200'


## POST /api/connector/v1/routingRules/getAll
-  the response property 'RoutingRules/items/ServiceId' became required for the status '200'


## POST /api/connector/v1/routingRules/update
- :warning: removed '#/components/schemas/RoutingRuleRouteType' from the 'RoutingRuleUpdates/items/AssignmentTargetType' request property 'anyOf' list
- :warning: removed the optional property 'Cursor' from the response with the '200' status
-  added '#/components/schemas/RoutingRuleAssignmentTargetType' to the 'RoutingRuleUpdates/items/AssignmentTargetType' request property 'anyOf' list
-  the response property 'RoutingRules/items/ServiceId' became required for the status '200'



# 2025-09-23


## POST /api/connector/v1/services/getAll
-  added the new optional request property 'ServiceType'



# 2025-09-20


## POST /api/connector/v1/accountingItems/getAll
- :warning: request property 'States/items/' was restricted to a list of enum values
- :warning: the response property 'OrderItems/items/Data/Value' became nullable for the status '200'
- :warning: the response property 'PaymentItems/items/Data/Value' became nullable for the status '200'
- :warning: removed the request property 'EndUtc'
- :warning: removed the request property 'Extent/allOf[subschema #1: AccountingItemExtent -> subschema #1: Accounting item extent]/AccountingItems'
- :warning: removed the request property 'StartUtc'
- :warning: removed the request property 'TimeFilter'
- :warning: removed the optional property 'AccountingItems' from the response with the '200' status
-  added the new 'Canceled' enum value to the request property 'States/items/'
-  added the new 'Closed' enum value to the request property 'States/items/'
-  added the new 'Inactive' enum value to the request property 'States/items/'
-  added the new 'Open' enum value to the request property 'States/items/'
-  the response property 'OrderItems/items/AccountId' became required for the status '200'
-  the response property 'OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'OrderItems/items/Amount' became required for the status '200'
-  the response property 'OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'OrderItems/items/Data' became required for the status '200'
-  the response property 'OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'OrderItems/items/Id' became required for the status '200'
-  the response property 'OrderItems/items/OrderId' became required for the status '200'
-  the response property 'OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'OrderItems/items/UpdaterProfileId' became required for the status '200'
-  the response property 'PaymentItems/items/AccountId' became required for the status '200'
-  the response property 'PaymentItems/items/AccountingState' became required for the status '200'
-  the response property 'PaymentItems/items/Amount' became required for the status '200'
-  the response property 'PaymentItems/items/ConsumedUtc' became required for the status '200'
-  the response property 'PaymentItems/items/Data' became required for the status '200'
-  the response property 'PaymentItems/items/Data/Value/oneOf[subschema #2: InvoicePaymentData -> subschema #2: Invoice payment item data]/InvoiceId' became required for the status '200'
-  the response property 'PaymentItems/items/Id' became required for the status '200'
-  the response property 'PaymentItems/items/OriginalAmount' became required for the status '200'
-  the response property 'PaymentItems/items/State' became required for the status '200'


## POST /api/connector/v1/accountingItems/update
- :warning: the response property 'OrderItems/items/Data/Value' became nullable for the status '200'
- :warning: the response property 'PaymentItems/items/Data/Value' became nullable for the status '200'
- :warning: removed the optional property 'AccountingItems' from the response with the '200' status
- :warning: removed the optional property 'CreditCardTransactions' from the response with the '200' status
-  the response property 'OrderItems/items/AccountId' became required for the status '200'
-  the response property 'OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'OrderItems/items/Amount' became required for the status '200'
-  the response property 'OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'OrderItems/items/Data' became required for the status '200'
-  the response property 'OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'OrderItems/items/Id' became required for the status '200'
-  the response property 'OrderItems/items/OrderId' became required for the status '200'
-  the response property 'OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'OrderItems/items/UpdaterProfileId' became required for the status '200'
-  the response property 'PaymentItems/items/AccountId' became required for the status '200'
-  the response property 'PaymentItems/items/AccountingState' became required for the status '200'
-  the response property 'PaymentItems/items/Amount' became required for the status '200'
-  the response property 'PaymentItems/items/ConsumedUtc' became required for the status '200'
-  the response property 'PaymentItems/items/Data' became required for the status '200'
-  the response property 'PaymentItems/items/Data/Value/oneOf[subschema #2: InvoicePaymentData -> subschema #2: Invoice payment item data]/InvoiceId' became required for the status '200'
-  the response property 'PaymentItems/items/Id' became required for the status '200'
-  the response property 'PaymentItems/items/OriginalAmount' became required for the status '200'
-  the response property 'PaymentItems/items/State' became required for the status '200'


## POST /api/connector/v1/bills/add
- :warning: the response property 'Bills/items/OrderItems/items/Data/Value' became nullable for the status '200'
- :warning: the response property 'Bills/items/PaymentItems/items/Data/Value' became nullable for the status '200'
-  the response property 'Bills/items/OrderItems/items/AccountId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Amount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Id' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/OrderId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UpdaterProfileId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/AccountId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/AccountingState' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Amount' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/ConsumedUtc' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Data' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Data/Value/oneOf[subschema #2: InvoicePaymentData -> subschema #2: Invoice payment item data]/InvoiceId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Id' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/State' became required for the status '200'


## POST /api/connector/v1/bills/close
- :warning: the response property 'Bills/items/OrderItems/items/Data/Value' became nullable for the status '200'
- :warning: the response property 'Bills/items/PaymentItems/items/Data/Value' became nullable for the status '200'
-  the response property 'Bills/items/OrderItems/items/AccountId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Amount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Id' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/OrderId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UpdaterProfileId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/AccountId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/AccountingState' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Amount' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/ConsumedUtc' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Data' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Data/Value/oneOf[subschema #2: InvoicePaymentData -> subschema #2: Invoice payment item data]/InvoiceId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Id' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/State' became required for the status '200'


## POST /api/connector/v1/bills/getAll
- :warning: the response property 'Bills/items/OrderItems/items/Data/Value' became nullable for the status '200'
- :warning: the response property 'Bills/items/PaymentItems/items/Data/Value' became nullable for the status '200'
-  the response property 'Bills/items/OrderItems/items/AccountId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Amount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Id' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/OrderId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UpdaterProfileId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/AccountId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/AccountingState' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Amount' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/ConsumedUtc' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Data' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Data/Value/oneOf[subschema #2: InvoicePaymentData -> subschema #2: Invoice payment item data]/InvoiceId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Id' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/State' became required for the status '200'


## POST /api/connector/v1/bills/update
- :warning: the response property 'Bills/items/OrderItems/items/Data/Value' became nullable for the status '200'
- :warning: the response property 'Bills/items/PaymentItems/items/Data/Value' became nullable for the status '200'
-  the response property 'Bills/items/OrderItems/items/AccountId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Amount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/Id' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/OrderId' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'Bills/items/OrderItems/items/UpdaterProfileId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/AccountId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/AccountingState' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Amount' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/ConsumedUtc' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Data' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Data/Value/oneOf[subschema #2: InvoicePaymentData -> subschema #2: Invoice payment item data]/InvoiceId' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/Id' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Bills/items/PaymentItems/items/State' became required for the status '200'


## POST /api/connector/v1/commands/getAllActive
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Value' became nullable for the status '200'
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/Value' became nullable for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/AccountId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Amount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Id' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/OrderId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/UpdaterProfileId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/AccountId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/AccountingState' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Amount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/ConsumedUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/Value/oneOf[subschema #2: InvoicePaymentData -> subschema #2: Invoice payment item data]/InvoiceId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Id' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/State' became required for the status '200'


## POST /api/connector/v1/commands/getAllByIds
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Value' became nullable for the status '200'
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/Value' became nullable for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/AccountId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Amount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Id' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/OrderId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/UpdaterProfileId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/AccountId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/AccountingState' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Amount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/ConsumedUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/Value/oneOf[subschema #2: InvoicePaymentData -> subschema #2: Invoice payment item data]/InvoiceId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Id' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/State' became required for the status '200'


## POST /api/connector/v1/creditCards/addTokenized
-  added the new optional request property 'EnterpriseId'


## POST /api/connector/v1/customers/getOpenItems
- :warning: the response property 'Customers/items/OrderItems/items/Data/Value' became nullable for the status '200'
- :warning: the response property 'Customers/items/PaymentItems/items/Data/Value' became nullable for the status '200'
-  the response property 'Customers/items/OrderItems/items/AccountId' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/Amount' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/Data' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/Id' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/OrderId' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'Customers/items/OrderItems/items/UpdaterProfileId' became required for the status '200'
-  the response property 'Customers/items/PaymentItems/items/AccountId' became required for the status '200'
-  the response property 'Customers/items/PaymentItems/items/AccountingState' became required for the status '200'
-  the response property 'Customers/items/PaymentItems/items/Amount' became required for the status '200'
-  the response property 'Customers/items/PaymentItems/items/ConsumedUtc' became required for the status '200'
-  the response property 'Customers/items/PaymentItems/items/Data' became required for the status '200'
-  the response property 'Customers/items/PaymentItems/items/Data/Value/oneOf[subschema #2: InvoicePaymentData -> subschema #2: Invoice payment item data]/InvoiceId' became required for the status '200'
-  the response property 'Customers/items/PaymentItems/items/Id' became required for the status '200'
-  the response property 'Customers/items/PaymentItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Customers/items/PaymentItems/items/State' became required for the status '200'


## POST /api/connector/v1/loyaltyMemberships/delete
-  added the new optional request property 'ChainId'


## POST /api/connector/v1/paymentRequests/add
- :warning: removed the optional property 'Cursor' from the response with the '200' status


## POST /api/connector/v1/paymentRequests/cancel
- :warning: removed the optional property 'Cursor' from the response with the '200' status


## POST /api/connector/v1/reservations/getAll
- :warning: the response property 'OrderItems/items/Data/Value' became nullable for the status '200'
-  the response property 'OrderItems/items/AccountId' became required for the status '200'
-  the response property 'OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'OrderItems/items/Amount' became required for the status '200'
-  the response property 'OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'OrderItems/items/Data' became required for the status '200'
-  the response property 'OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'OrderItems/items/Id' became required for the status '200'
-  the response property 'OrderItems/items/OrderId' became required for the status '200'
-  the response property 'OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'OrderItems/items/UpdaterProfileId' became required for the status '200'


## POST /api/connector/v1/reservations/getAllItems
- :warning: the response property 'Reservations/items/OrderItems/items/Data/Value' became nullable for the status '200'
-  the response property 'Reservations/items/OrderItems/items/AccountId' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/Amount' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/Data' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/Id' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/OrderId' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'Reservations/items/OrderItems/items/UpdaterProfileId' became required for the status '200'


## POST /api/connector/v1/reservations/update
- :warning: the response property 'OrderItems/items/Data/Value' became nullable for the status '200'
-  the response property 'OrderItems/items/AccountId' became required for the status '200'
-  the response property 'OrderItems/items/AccountingState' became required for the status '200'
-  the response property 'OrderItems/items/Amount' became required for the status '200'
-  the response property 'OrderItems/items/CreatedUtc' became required for the status '200'
-  the response property 'OrderItems/items/CreatorProfileId' became required for the status '200'
-  the response property 'OrderItems/items/Data' became required for the status '200'
-  the response property 'OrderItems/items/Data/Value/oneOf[subschema #1: RebateOrderItemData -> subschema #1: Rebate order item data]/RebatedItemId' became required for the status '200'
-  the response property 'OrderItems/items/Data/Value/oneOf[subschema #2: ProductOrderItemData -> subschema #2: Product order item data]/ProductId' became required for the status '200'
-  the response property 'OrderItems/items/Id' became required for the status '200'
-  the response property 'OrderItems/items/OrderId' became required for the status '200'
-  the response property 'OrderItems/items/OriginalAmount' became required for the status '200'
-  the response property 'OrderItems/items/RevenueType' became required for the status '200'
-  the response property 'OrderItems/items/UnitAmount' became required for the status '200'
-  the response property 'OrderItems/items/UpdatedUtc' became required for the status '200'
-  the response property 'OrderItems/items/UpdaterProfileId' became required for the status '200'



# 2025-09-18


## POST /api/connector/v1/availabilityBlocks/add
-  added the new optional request property 'AvailabilityBlocks/items/PickupDistribution'


## POST /api/connector/v1/availabilityBlocks/getAll
- :warning: request property 'ActivityStates/items/' was restricted to a list of enum values
-  added the new 'Active' enum value to the request property 'ActivityStates/items/'
-  added the new 'Deleted' enum value to the request property 'ActivityStates/items/'



# 2025-09-17


## POST /api/connector/v1/reservations/getAll
-  the response property 'ResourceAccessTokens/items/Permissions' became required for the status '200'
-  the response property 'ResourceAccessTokens/items/Value' became required for the status '200'


## POST /api/connector/v1/reservations/update
-  the response property 'ResourceAccessTokens/items/Permissions' became required for the status '200'
-  the response property 'ResourceAccessTokens/items/Value' became required for the status '200'


## POST /api/connector/v1/resourceAccessTokens/add
- :warning: request property 'ResourceAccessTokenParameters/items/Type' was restricted to a list of enum values
- :warning: the request property 'ResourceAccessTokenParameters/items/Permissions' became not nullable
- :warning: the request property 'ResourceAccessTokenParameters/items/Type' became not nullable
- :warning: the request property 'ResourceAccessTokenParameters/items/ValidityEndUtc' became not nullable
- :warning: the request property 'ResourceAccessTokenParameters/items/ValidityStartUtc' became not nullable
- :warning: the request property 'ResourceAccessTokenParameters/items/Value' became not nullable
- :warning: the request property 'ResourceAccessTokenParameters/items/Permissions' became required
- :warning: the request property 'ResourceAccessTokenParameters/items/ServiceOrderId' became required
- :warning: the request property 'ResourceAccessTokenParameters/items/Type' became required
- :warning: the request property 'ResourceAccessTokenParameters/items/ValidityEndUtc' became required
- :warning: the request property 'ResourceAccessTokenParameters/items/ValidityStartUtc' became required
- :warning: the request property 'ResourceAccessTokenParameters/items/Value' became required
- :warning: the 'ResourceAccessTokenParameters/items/ValidityEndUtc' request property's minLength was increased from '0' to '1'
- :warning: the 'ResourceAccessTokenParameters/items/ValidityStartUtc' request property's minLength was increased from '0' to '1'
- :warning: the 'ResourceAccessTokenParameters/items/Value' request property's minLength was increased from '0' to '1'
- :warning: the 'ResourceAccessTokenParameters/items/Value' request property's maxLength was set to '255'
- :warning: removed the optional property 'Cursor' from the response with the '200' status
-  added the new 'PinCode' enum value to the request property 'ResourceAccessTokenParameters/items/Type'
-  added the new 'RfidTag' enum value to the request property 'ResourceAccessTokenParameters/items/Type'
-  the response property 'ResourceAccessTokens' became required for the status '200'
-  the response property 'ResourceAccessTokens/items/Permissions' became required for the status '200'
-  the response property 'ResourceAccessTokens/items/Value' became required for the status '200'


## POST /api/connector/v1/resourceAccessTokens/delete
- :warning: the request property 'Ids' became not nullable
- :warning: the request property 'Ids' became required


## POST /api/connector/v1/resourceAccessTokens/getAll
-  the response property 'ResourceAccessTokens' became required for the status '200'
-  the response property 'ResourceAccessTokens/items/Permissions' became required for the status '200'
-  the response property 'ResourceAccessTokens/items/Value' became required for the status '200'


## POST /api/connector/v1/resourceAccessTokens/update
- :warning: the request property 'ResourceAccessTokenUpdates/items/ResourceAccessTokenId' became required
- :warning: removed the optional property 'Cursor' from the response with the '200' status
-  the response property 'ResourceAccessTokens' became required for the status '200'
-  the response property 'ResourceAccessTokens/items/Permissions' became required for the status '200'
-  the response property 'ResourceAccessTokens/items/Value' became required for the status '200'


## POST /api/connector/v1/resourceBlocks/add
- :warning: removed the optional property 'Cursor' from the response with the '200' status



# 2025-09-16


## POST /api/connector/v1/accountingItems/getAll
- :warning: the response property 'OrderItems/items/Data' became nullable for the status '200'
- :warning: the response property 'PaymentItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/accountingItems/update
- :warning: the response property 'OrderItems/items/Data' became nullable for the status '200'
- :warning: the response property 'PaymentItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/bills/add
- :warning: the response property 'Bills/items/AssigneeData' became nullable for the status '200'
- :warning: the response property 'Bills/items/OrderItems/items/Data' became nullable for the status '200'
- :warning: the response property 'Bills/items/OwnerData' became nullable for the status '200'
- :warning: the response property 'Bills/items/PaymentItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/bills/close
- :warning: the response property 'Bills/items/AssigneeData' became nullable for the status '200'
- :warning: the response property 'Bills/items/OrderItems/items/Data' became nullable for the status '200'
- :warning: the response property 'Bills/items/OwnerData' became nullable for the status '200'
- :warning: the response property 'Bills/items/PaymentItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/bills/getAll
- :warning: the response property 'Bills/items/AssigneeData' became nullable for the status '200'
- :warning: the response property 'Bills/items/OrderItems/items/Data' became nullable for the status '200'
- :warning: the response property 'Bills/items/OwnerData' became nullable for the status '200'
- :warning: the response property 'Bills/items/PaymentItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/bills/getPdf
-  the response property 'Result' became required for the status '200'


## POST /api/connector/v1/bills/update
- :warning: the response property 'Bills/items/AssigneeData' became nullable for the status '200'
- :warning: the response property 'Bills/items/OrderItems/items/Data' became nullable for the status '200'
- :warning: the response property 'Bills/items/OwnerData' became nullable for the status '200'
- :warning: the response property 'Bills/items/PaymentItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/commands/getAllActive
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData' became nullable for the status '200'
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data' became nullable for the status '200'
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData' became nullable for the status '200'
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/commands/getAllByIds
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData' became nullable for the status '200'
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data' became nullable for the status '200'
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData' became nullable for the status '200'
- :warning: the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/companyContracts/add
- :warning: the request property 'TravelAgencyContracts/items/Options' became not nullable
- :warning: the request property 'TravelAgencyContracts/items/Options' became required
- :warning: the request property 'TravelAgencyContracts/items/Options/allOf[subschema #1: TravelAgencyContractOptions -> subschema #1: Travel agency contract options]/IncludeCancellationFeeInCommissionEstimate' became required
- :warning: the request property 'TravelAgencyContracts/items/Options/allOf[subschema #1: TravelAgencyContractOptions -> subschema #1: Travel agency contract options]/SkipAutomaticSettlement' became required
- :warning: removed the optional property 'Cursor' from the response with the '200' status
-  the response property 'TravelAgencyContracts/items/Options' became required for the status '200'
-  the response property 'TravelAgencyContracts/items/Options/allOf[subschema #1: TravelAgencyContractOptions -> subschema #1: Travel agency contract options]/IncludeCancellationFeeInCommissionEstimate' became required for the status '200'
-  the response property 'TravelAgencyContracts/items/Options/allOf[subschema #1: TravelAgencyContractOptions -> subschema #1: Travel agency contract options]/SkipAutomaticSettlement' became required for the status '200'


## POST /api/connector/v1/companyContracts/getAll
-  the request property 'ServiceIds' became nullable
-  the request property 'ServiceIds' became optional
-  the response property 'TravelAgencyContracts/items/Options' became required for the status '200'
-  the response property 'TravelAgencyContracts/items/Options/allOf[subschema #1: TravelAgencyContractOptions -> subschema #1: Travel agency contract options]/IncludeCancellationFeeInCommissionEstimate' became required for the status '200'
-  the response property 'TravelAgencyContracts/items/Options/allOf[subschema #1: TravelAgencyContractOptions -> subschema #1: Travel agency contract options]/SkipAutomaticSettlement' became required for the status '200'


## POST /api/connector/v1/companyContracts/update
- :warning: the request property 'TravelAgencyContractUpdates/items/Options/allOf[subschema #1: TravelAgencyContractOptionsParameters -> subschema #1: Travel agency contract update options]/IncludeCancellationFeeInCommissionEstimate' became not nullable
- :warning: the request property 'TravelAgencyContractUpdates/items/Options/allOf[subschema #1: TravelAgencyContractOptionsParameters -> subschema #1: Travel agency contract update options]/SkipAutomaticSettlement' became not nullable
- :warning: the request property 'TravelAgencyContractUpdates/items/Options/allOf[subschema #1: TravelAgencyContractOptionsParameters -> subschema #1: Travel agency contract update options]/IncludeCancellationFeeInCommissionEstimate' became required
- :warning: the request property 'TravelAgencyContractUpdates/items/Options/allOf[subschema #1: TravelAgencyContractOptionsParameters -> subschema #1: Travel agency contract update options]/SkipAutomaticSettlement' became required
- :warning: removed the optional property 'Cursor' from the response with the '200' status
-  the response property 'TravelAgencyContracts/items/Options' became required for the status '200'
-  the response property 'TravelAgencyContracts/items/Options/allOf[subschema #1: TravelAgencyContractOptions -> subschema #1: Travel agency contract options]/IncludeCancellationFeeInCommissionEstimate' became required for the status '200'
-  the response property 'TravelAgencyContracts/items/Options/allOf[subschema #1: TravelAgencyContractOptions -> subschema #1: Travel agency contract options]/SkipAutomaticSettlement' became required for the status '200'


## POST /api/connector/v1/customers/getOpenItems
- :warning: the response property 'Customers/items/OrderItems/items/Data' became nullable for the status '200'
- :warning: the response property 'Customers/items/PaymentItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/products/getAll
-  the response property 'CustomerProducts/items/Pricing' became required for the status '200'
-  the response property 'Products/items/Pricing' became required for the status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: the response property 'OrderItems/items/Data' became nullable for the status '200'
-  the response property 'Products/items/Pricing' became required for the status '200'


## POST /api/connector/v1/reservations/getAllItems
- :warning: the response property 'Reservations/items/OrderItems/items/Data' became nullable for the status '200'


## POST /api/connector/v1/reservations/update
- :warning: the response property 'OrderItems/items/Data' became nullable for the status '200'
-  the response property 'Products/items/Pricing' became required for the status '200'


## POST /api/connector/v1/resources/update
-  the request property 'ResourceUpdates/items/Data' became nullable


## POST /api/connector/v1/rules/getAll
- :warning: the response property 'RuleActions/items/Data' became nullable for the status '200'



# 2025-09-13


## POST /api/connector/v1/availabilityBlocks/add
-  added the required property 'AvailabilityBlocks/items/BusinessSegmentId' to the response with the '200' status


## POST /api/connector/v1/availabilityBlocks/getAll
-  added the required property 'AvailabilityBlocks/items/BusinessSegmentId' to the response with the '200' status


## POST /api/connector/v1/availabilityBlocks/update
-  added the required property 'AvailabilityBlocks/items/BusinessSegmentId' to the response with the '200' status



# 2025-09-12


## POST /api/connector/v1/reservations/getAll
- :warning: the 'Resources/items/State' response property's minLength was decreased from '1' to '0' for the response status '200'
- :warning: added 'subschema #2: Object resource data, subschema #3: Person resource data' to the 'Resources/items/Data/Value' response property 'oneOf' list for the response status '200'
- :warning: added the new 'Clean' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Dirty' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Inspected' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Object' enum value to the 'Resources/items/Data/Discriminator' response property for the response status '200'
- :warning: added the new 'OutOfOrder' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'OutOfService' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Person' enum value to the 'Resources/items/Data/Discriminator' response property for the response status '200'
- :warning: added the new 'Space' enum value to the 'Resources/items/Data/Discriminator' response property for the response status '200'
-  removed 'subschema #2, subschema #3' from the 'Resources/items/Data/Value' response property 'oneOf' list for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: the 'Resources/items/State' response property's minLength was decreased from '1' to '0' for the response status '200'
- :warning: added 'subschema #2: Object resource data, subschema #3: Person resource data' to the 'Resources/items/Data/Value' response property 'oneOf' list for the response status '200'
- :warning: added the new 'Clean' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Dirty' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Inspected' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Object' enum value to the 'Resources/items/Data/Discriminator' response property for the response status '200'
- :warning: added the new 'OutOfOrder' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'OutOfService' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Person' enum value to the 'Resources/items/Data/Discriminator' response property for the response status '200'
- :warning: added the new 'Space' enum value to the 'Resources/items/Data/Discriminator' response property for the response status '200'
-  removed 'subschema #2, subschema #3' from the 'Resources/items/Data/Value' response property 'oneOf' list for the response status '200'


## POST /api/connector/v1/resources/getAll
- :warning: the request property 'Extent' became not nullable
- :warning: the request property 'Extent' became required
- :warning: the 'Resources/items/State' response property's minLength was decreased from '1' to '0' for the response status '200'
- :warning: added 'subschema #2: Object resource data, subschema #3: Person resource data' to the 'Resources/items/Data/Value' response property 'oneOf' list for the response status '200'
- :warning: added the new 'Clean' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Dirty' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Inspected' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Object' enum value to the 'Resources/items/Data/Discriminator' response property for the response status '200'
- :warning: added the new 'OutOfOrder' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'OutOfService' enum value to the 'Resources/items/State' response property for the response status '200'
- :warning: added the new 'Person' enum value to the 'Resources/items/Data/Discriminator' response property for the response status '200'
- :warning: added the new 'Space' enum value to the 'Resources/items/Data/Discriminator' response property for the response status '200'
-  the request property 'Extent/allOf[subschema #1: ResourceExtent -> subschema #1: Resource extent]/Inactive' became nullable
-  the request property 'Extent/allOf[subschema #1: ResourceExtent -> subschema #1: Resource extent]/ResourceCategories' became nullable
-  the request property 'Extent/allOf[subschema #1: ResourceExtent -> subschema #1: Resource extent]/ResourceCategoryAssignments' became nullable
-  the request property 'Extent/allOf[subschema #1: ResourceExtent -> subschema #1: Resource extent]/ResourceCategoryImageAssignments' became nullable
-  the request property 'Extent/allOf[subschema #1: ResourceExtent -> subschema #1: Resource extent]/ResourceFeatureAssignments' became nullable
-  the request property 'Extent/allOf[subschema #1: ResourceExtent -> subschema #1: Resource extent]/ResourceFeatures' became nullable
-  the request property 'Extent/allOf[subschema #1: ResourceExtent -> subschema #1: Resource extent]/Resources' became nullable
-  removed 'subschema #2, subschema #3' from the 'Resources/items/Data/Value' response property 'oneOf' list for the response status '200'


## POST /api/connector/v1/resources/getOccupancyState
-  added '#/components/schemas/ResourceState' to the 'ResourceCategoryOccupancyStates/items/ResourceOccupancyStates/items/ResourceState' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/ResourceStateEnum' from the 'ResourceCategoryOccupancyStates/items/ResourceOccupancyStates/items/ResourceState' response property 'allOf' list for the response status '200'


## POST /api/connector/v1/resources/update
- :warning: removed '#/components/schemas/SpaceData, subschema #2, subschema #3' from the 'ResourceUpdates/items/Data/Value' request property 'oneOf' list
-  added '#/components/schemas/SpaceDataUpdateParameters, subschema #2: Object resource data update, subschema #3: Person resource data update' to the 'ResourceUpdates/items/Data/Value' request property 'oneOf' list



# 2025-09-11


## POST /api/connector/v1/loyaltyPrograms/add
- :warning: removed '#/components/schemas/LoyaltyProgramSubscription' from the 'LoyaltyPrograms/items/Subscription' request property 'anyOf' list
- :warning: removed '#/components/schemas/LoyaltyProgramType' from the 'LoyaltyPrograms/items/Type' request property 'anyOf' list
- :warning: request property 'LoyaltyPrograms/items/Subscription' was restricted to a list of enum values
- :warning: request property 'LoyaltyPrograms/items/Type' was restricted to a list of enum values
- :warning: the request property 'LoyaltyPrograms/items/Subscription' became not nullable
- :warning: the request property 'LoyaltyPrograms/items/Type' became not nullable
- :warning: the request property 'LoyaltyPrograms/items/Subscription' became required
- :warning: the request property 'LoyaltyPrograms/items/Type' became required
- :warning: the 'LoyaltyPrograms/items/Subscription' request property type/format changed from ''/'' to 'string'/''
- :warning: the 'LoyaltyPrograms/items/Type' request property type/format changed from ''/'' to 'string'/''
- :warning: the 'LoyaltyPrograms' response property's minItems was decreased from '1' to '0' for the response status '200'
- :warning: the 'LoyaltyPrograms/items/Subscription' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'LoyaltyPrograms/items/Type' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: removed the optional property 'Cursor' from the response with the '200' status
- :warning: added the new 'ExternalPartner' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
- :warning: added the new 'Free' enum value to the 'LoyaltyPrograms/items/Subscription' response property for the response status '200'
- :warning: added the new 'Hotel' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
- :warning: added the new 'Paid' enum value to the 'LoyaltyPrograms/items/Subscription' response property for the response status '200'
- :warning: added the new 'SoftBrand' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
- :warning: added the new 'Unknown' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
-  added the new 'ExternalPartner' enum value to the request property 'LoyaltyPrograms/items/Type'
-  added the new 'Free' enum value to the request property 'LoyaltyPrograms/items/Subscription'
-  added the new 'Hotel' enum value to the request property 'LoyaltyPrograms/items/Type'
-  added the new 'Paid' enum value to the request property 'LoyaltyPrograms/items/Subscription'
-  added the new 'SoftBrand' enum value to the request property 'LoyaltyPrograms/items/Type'
-  added the new 'Unknown' enum value to the request property 'LoyaltyPrograms/items/Type'
-  removed '#/components/schemas/LoyaltyProgramSubscription' from the 'LoyaltyPrograms/items/Subscription' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/LoyaltyProgramType' from the 'LoyaltyPrograms/items/Type' response property 'anyOf' list for the response status '200'
-  the response property 'LoyaltyPrograms/items/Subscription' became required for the status '200'
-  the response property 'LoyaltyPrograms/items/Type' became required for the status '200'


## POST /api/connector/v1/loyaltyPrograms/getAll
- :warning: the 'LoyaltyPrograms/items/Subscription' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'LoyaltyPrograms/items/Type' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'ExternalPartner' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
- :warning: added the new 'Free' enum value to the 'LoyaltyPrograms/items/Subscription' response property for the response status '200'
- :warning: added the new 'Hotel' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
- :warning: added the new 'Paid' enum value to the 'LoyaltyPrograms/items/Subscription' response property for the response status '200'
- :warning: added the new 'SoftBrand' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
- :warning: added the new 'Unknown' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
-  removed '#/components/schemas/LoyaltyProgramSubscription' from the 'LoyaltyPrograms/items/Subscription' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/LoyaltyProgramType' from the 'LoyaltyPrograms/items/Type' response property 'anyOf' list for the response status '200'
-  the response property 'LoyaltyPrograms/items/Subscription' became required for the status '200'
-  the response property 'LoyaltyPrograms/items/Type' became required for the status '200'


## POST /api/connector/v1/loyaltyPrograms/update
- :warning: added '#/components/schemas/LoyaltyProgramSubscriptionUpdateValue' to the 'LoyaltyProgramUpdates/items/Subscription' request property 'allOf' list
- :warning: added '#/components/schemas/LoyaltyProgramTypeUpdateValue' to the 'LoyaltyProgramUpdates/items/Type' request property 'allOf' list
- :warning: removed '#/components/schemas/LoyaltyProgramSubscription' from the 'LoyaltyProgramUpdates/items/Subscription' request property 'anyOf' list
- :warning: removed '#/components/schemas/LoyaltyProgramType' from the 'LoyaltyProgramUpdates/items/Type' request property 'anyOf' list
- :warning: the 'LoyaltyPrograms' response property's minItems was decreased from '1' to '0' for the response status '200'
- :warning: the 'LoyaltyPrograms/items/Subscription' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'LoyaltyPrograms/items/Type' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: removed '#/components/schemas/StringUpdateValue' from the 'LoyaltyProgramUpdates/items/Subscription' request property 'allOf' list
- :warning: removed '#/components/schemas/StringUpdateValue' from the 'LoyaltyProgramUpdates/items/Type' request property 'allOf' list
- :warning: removed the optional property 'Cursor' from the response with the '200' status
- :warning: added the new 'ExternalPartner' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
- :warning: added the new 'Free' enum value to the 'LoyaltyPrograms/items/Subscription' response property for the response status '200'
- :warning: added the new 'Hotel' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
- :warning: added the new 'Paid' enum value to the 'LoyaltyPrograms/items/Subscription' response property for the response status '200'
- :warning: added the new 'SoftBrand' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
- :warning: added the new 'Unknown' enum value to the 'LoyaltyPrograms/items/Type' response property for the response status '200'
-  removed '#/components/schemas/LoyaltyProgramSubscription' from the 'LoyaltyPrograms/items/Subscription' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/LoyaltyProgramType' from the 'LoyaltyPrograms/items/Type' response property 'anyOf' list for the response status '200'
-  the response property 'LoyaltyPrograms/items/Subscription' became required for the status '200'
-  the response property 'LoyaltyPrograms/items/Type' became required for the status '200'



# 2025-09-10


## POST /api/connector/v1/availabilityBlocks/add
-  added the new optional request property 'AvailabilityBlocks/items/BusinessSegmentId'


## POST /api/connector/v1/availabilityBlocks/update
-  added the new optional request property 'AvailabilityBlocks/items/BusinessSegmentId'



# 2025-09-06


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'DE_NATO' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/products/getAll
- :warning: added the new 'DE_NATO' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'DE_NATO' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/add
- :warning: added the new 'DE_NATO' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/getAll
- :warning: added the new 'DE_NATO' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/set
- :warning: added the new 'DE_NATO' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'DE_NATO' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'DE_NATO' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'



# 2025-09-05


## POST /api/connector/v1/orders/add
- :warning: the request property 'AccountId' became not nullable
- :warning: the request property 'AccountId' became required
- :warning: removed the request property 'Items/items/Category'
- :warning: removed the optional property 'ChargeId' from the response with the '200' status
-  the request property 'Options/allOf[subschema #1: OrderAdditionOptions -> subschema #1: Order addition options]/DisableItemGrouping' became nullable



# 2025-09-04


## POST /api/connector/v1/resourceCategoryImageAssignments/getAll
-  added the required property 'ResourceCategoryImageAssignments/items/Ordering' to the response with the '200' status


## POST /api/connector/v1/resources/getAll
-  added the required property 'ResourceCategoryImageAssignments/items/Ordering' to the response with the '200' status



# 2025-09-02


## POST /api/connector/v1/messageThreads/add
- :warning: removed the optional property 'Cursor' from the response with the '200' status


## POST /api/connector/v1/messages/add
- :warning: the 'Messages/items/Message/allOf[subschema #1: Message]/Sender' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: removed the request property 'Messages/items/AccessToken'
- :warning: removed the request property 'Messages/items/Client'
- :warning: removed the request property 'Messages/items/ClientToken'
-  added '#/components/schemas/SenderCoproduct' to the 'Messages/items/Message/allOf[subschema #1: Message]/Sender' response property 'allOf' list for the response status '200'
-  the response property 'Messages/items/Message' became required for the status '200'
-  removed the 'Application' enum value from the 'Messages/items/Message/allOf[subschema #1: Message]/Sender' response property for the response status '200'
-  removed the 'Enterprise' enum value from the 'Messages/items/Message/allOf[subschema #1: Message]/Sender' response property for the response status '200'


## POST /api/connector/v1/messages/getAll
- :warning: the 'Messages/items/Sender' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added '#/components/schemas/SenderCoproduct' to the 'Messages/items/Sender' response property 'allOf' list for the response status '200'
-  removed the 'Application' enum value from the 'Messages/items/Sender' response property for the response status '200'
-  removed the 'Enterprise' enum value from the 'Messages/items/Sender' response property for the response status '200'



# 2025-08-28


## POST /api/connector/v1/creditCards/addTokenized
- :warning: removed the request property 'CreditCardData/allOf[subschema #1: CreditCardData -> subschema #1: Credit card data]/ObfuscatedNumber'


## POST /api/connector/v1/creditCards/charge
- :warning: the request property 'CreditCardId' became required
- :warning: removed the request property 'BillId'


## POST /api/connector/v1/creditCards/getAll
- :warning: the 'CreditCards/items/Type' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: added the new 'Disabled' enum value to the 'CreditCards/items/State' response property for the response status '200'
- :warning: added the new 'Enabled' enum value to the 'CreditCards/items/State' response property for the response status '200'
- :warning: added the new 'Gateway' enum value to the 'CreditCards/items/Kind' response property for the response status '200'
- :warning: added the new 'Physical' enum value to the 'CreditCards/items/Format' response property for the response status '200'
- :warning: added the new 'Terminal' enum value to the 'CreditCards/items/Kind' response property for the response status '200'
- :warning: added the new 'Virtual' enum value to the 'CreditCards/items/Format' response property for the response status '200'
-  added '#/components/schemas/CreditCardType' to the 'CreditCards/items/Type' response property 'anyOf' list for the response status '200'
-  the response property 'CreditCards' became required for the status '200'
-  the response property 'CreditCards/items/EnterpriseId' became required for the status '200'
-  the response property 'CreditCards/items/Format' became required for the status '200'
-  the response property 'CreditCards/items/Kind' became required for the status '200'
-  the response property 'CreditCards/items/State' became required for the status '200'


## POST /api/connector/v1/creditCards/getAllByCustomers
-  api path removed with deprecation


## POST /api/connector/v1/creditCards/getAllByIds
-  api path removed with deprecation



# 2025-08-27


## POST /api/connector/v1/companionships/getAll
-  the request property 'Extent/allOf[subschema #1: CompanionshipExtent -> subschema #1: Companionship extent]/Customers' became nullable
-  the request property 'Extent/allOf[subschema #1: CompanionshipExtent -> subschema #1: Companionship extent]/ReservationGroups' became nullable
-  the request property 'Extent/allOf[subschema #1: CompanionshipExtent -> subschema #1: Companionship extent]/Reservations' became nullable


## POST /api/connector/v1/productServiceOrders/getAll
- :warning: the 'ProductServiceOrders/items/Origin' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: the 'ProductServiceOrders/items/State' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added '#/components/schemas/AccountTypeEnum' to the 'ProductServiceOrders/items/AccountType' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/ServiceOrderCommanderOriginEnum' to the 'ProductServiceOrders/items/CommanderOrigin' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/ServiceOrderOriginEnum' to the 'ProductServiceOrders/items/Origin' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/ServiceOrderStateEnum' to the 'ProductServiceOrders/items/State' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/AccountType' from the 'ProductServiceOrders/items/AccountType' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/ServiceOrderCommanderOrigin' from the 'ProductServiceOrders/items/CommanderOrigin' response property 'anyOf' list for the response status '200'
-  the response property 'ProductServiceOrders/items/AccountType' became required for the status '200'
-  the response property 'ProductServiceOrders/items/Number' became required for the status '200'
-  removed the 'Canceled' enum value from the 'ProductServiceOrders/items/State' response property for the response status '200'
-  removed the 'ChannelManager' enum value from the 'ProductServiceOrders/items/Origin' response property for the response status '200'
-  removed the 'Commander' enum value from the 'ProductServiceOrders/items/Origin' response property for the response status '200'
-  removed the 'Confirmed' enum value from the 'ProductServiceOrders/items/State' response property for the response status '200'
-  removed the 'Connector' enum value from the 'ProductServiceOrders/items/Origin' response property for the response status '200'
-  removed the 'Distributor' enum value from the 'ProductServiceOrders/items/Origin' response property for the response status '200'
-  removed the 'Import' enum value from the 'ProductServiceOrders/items/Origin' response property for the response status '200'
-  removed the 'Inquired' enum value from the 'ProductServiceOrders/items/State' response property for the response status '200'
-  removed the 'Navigator' enum value from the 'ProductServiceOrders/items/Origin' response property for the response status '200'
-  removed the 'Optional' enum value from the 'ProductServiceOrders/items/State' response property for the response status '200'
-  removed the 'Processed' enum value from the 'ProductServiceOrders/items/State' response property for the response status '200'
-  removed the 'Requested' enum value from the 'ProductServiceOrders/items/State' response property for the response status '200'
-  removed the 'Started' enum value from the 'ProductServiceOrders/items/State' response property for the response status '200'



# 2025-08-26


## POST /api/connector/v1/configuration/get
-  added the optional property 'Enterprise/allOf[subschema #1: Enterprise]/BusinessDayClosingOffset' to the response with the '200' status


## POST /api/connector/v1/enterprises/getAll
-  added the optional property 'Enterprises/items/BusinessDayClosingOffset' to the response with the '200' status


## POST /api/connector/v1/exports/add
- :warning: added '#/components/schemas/ExportEntityTypeEnum' to the 'EntityType' request property 'allOf' list
- :warning: added '#/components/schemas/ExportScopeParameters' to the 'Scope' request property 'allOf' list
- :warning: removed the enum value 'AvailabilityAdjustment' of the request property 'EntityType'
- :warning: removed the enum value 'AvailabilityBlock' of the request property 'EntityType'
- :warning: removed the enum value 'Bill' of the request property 'EntityType'
- :warning: removed the enum value 'Company' of the request property 'EntityType'
- :warning: removed the enum value 'Customer' of the request property 'EntityType'
- :warning: removed the enum value 'LedgerEntry' of the request property 'EntityType'
- :warning: removed the enum value 'OrderItem' of the request property 'EntityType'
- :warning: removed the enum value 'Payment' of the request property 'EntityType'
- :warning: removed the enum value 'Reservation' of the request property 'EntityType'
- :warning: removed the enum value 'ResourceBlock' of the request property 'EntityType'
- :warning: the 'EntityType' request property type/format changed from 'string'/'' to ''/''
- :warning: the 'Export/allOf[subschema #1: Export]/EntityType' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: the 'Export/allOf[subschema #1: Export]/Status' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: removed '#/components/schemas/ExportScopeSelector' from the 'Scope' request property 'allOf' list
-  added the new optional request property 'Filters'
-  added the optional property 'Export/allOf[subschema #1: Export]/Filters' to the response with the '200' status
-  added '#/components/schemas/ExportEntityTypeEnum' to the 'Export/allOf[subschema #1: Export]/EntityType' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/ExportStatusEnum' to the 'Export/allOf[subschema #1: Export]/Status' response property 'allOf' list for the response status '200'
-  removed the 'AvailabilityAdjustment' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'AvailabilityBlock' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'Bill' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'Company' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'Customer' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'Expired' enum value from the 'Export/allOf[subschema #1: Export]/Status' response property for the response status '200'
-  removed the 'Failed' enum value from the 'Export/allOf[subschema #1: Export]/Status' response property for the response status '200'
-  removed the 'LedgerEntry' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'OrderItem' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'Payment' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'Pending' enum value from the 'Export/allOf[subschema #1: Export]/Status' response property for the response status '200'
-  removed the 'Processing' enum value from the 'Export/allOf[subschema #1: Export]/Status' response property for the response status '200'
-  removed the 'Reservation' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'ResourceBlock' enum value from the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  removed the 'Success' enum value from the 'Export/allOf[subschema #1: Export]/Status' response property for the response status '200'


## POST /api/connector/v1/exports/getAll
- :warning: the 'Exports/items/EntityType' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: the 'Exports/items/Status' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added the optional property 'Exports/items/Filters' to the response with the '200' status
-  added '#/components/schemas/ExportEntityTypeEnum' to the 'Exports/items/EntityType' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/ExportStatusEnum' to the 'Exports/items/Status' response property 'allOf' list for the response status '200'
-  removed the 'AvailabilityAdjustment' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'AvailabilityBlock' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'Bill' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'Company' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'Customer' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'Expired' enum value from the 'Exports/items/Status' response property for the response status '200'
-  removed the 'Failed' enum value from the 'Exports/items/Status' response property for the response status '200'
-  removed the 'LedgerEntry' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'OrderItem' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'Payment' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'Pending' enum value from the 'Exports/items/Status' response property for the response status '200'
-  removed the 'Processing' enum value from the 'Exports/items/Status' response property for the response status '200'
-  removed the 'Reservation' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'ResourceBlock' enum value from the 'Exports/items/EntityType' response property for the response status '200'
-  removed the 'Success' enum value from the 'Exports/items/Status' response property for the response status '200'


## POST /api/connector/v1/reservationGroups/getAll
- :warning: the response property 'ReservationGroups/items/Name' became nullable for the status '200'
- :warning: the response property 'ReservationGroups/items/Name' became optional for the status '200'
- :warning: the 'ReservationGroups/items/Name' response property's minLength was decreased from '1' to '0' for the response status '200'



# 2025-08-20


## POST /api/connector/v1/exports/add
-  added the new optional request property 'Scope'
-  added the required property 'Export/allOf[subschema #1: Export]/Scope' to the response with the '200' status


## POST /api/connector/v1/exports/getAll
-  added the required property 'Exports/items/Scope' to the response with the '200' status



# 2025-08-16


## POST /api/connector/v1/addresses/add
- :warning: the 'Addresses/items/AccountType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'Company' enum value to the 'Addresses/items/AccountType' response property for the response status '200'
- :warning: added the new 'Customer' enum value to the 'Addresses/items/AccountType' response property for the response status '200'
-  removed '#/components/schemas/AccountType' from the 'Addresses/items/AccountType' response property 'anyOf' list for the response status '200'
-  the response property 'Addresses/items/AccountType' became required for the status '200'


## POST /api/connector/v1/addresses/getAll
- :warning: the 'Addresses/items/AccountType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'Company' enum value to the 'Addresses/items/AccountType' response property for the response status '200'
- :warning: added the new 'Customer' enum value to the 'Addresses/items/AccountType' response property for the response status '200'
-  removed '#/components/schemas/AccountType' from the 'Addresses/items/AccountType' response property 'anyOf' list for the response status '200'
-  the response property 'Addresses/items/AccountType' became required for the status '200'


## POST /api/connector/v1/addresses/update
- :warning: the 'Addresses/items/AccountType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'Company' enum value to the 'Addresses/items/AccountType' response property for the response status '200'
- :warning: added the new 'Customer' enum value to the 'Addresses/items/AccountType' response property for the response status '200'
-  removed '#/components/schemas/AccountType' from the 'Addresses/items/AccountType' response property 'anyOf' list for the response status '200'
-  the response property 'Addresses/items/AccountType' became required for the status '200'


## POST /api/connector/v1/bills/add
- :warning: the 'Bills/items/AssociatedAccountData/items/Discriminator' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'BillCompanyData' enum value to the 'Bills/items/AssociatedAccountData/items/Discriminator' response property for the response status '200'
- :warning: added the new 'BillCustomerData' enum value to the 'Bills/items/AssociatedAccountData/items/Discriminator' response property for the response status '200'
-  the response optional property 'Bills/items/AssociatedAccountData/items/Discriminator' became not read-only for the status '200'
-  removed '#/components/schemas/BillAssigneeDataDiscriminator' from the 'Bills/items/AssociatedAccountData/items/Discriminator' response property 'anyOf' list for the response status '200'
-  the response property 'Bills/items/AssociatedAccountData/items/Discriminator' became required for the status '200'


## POST /api/connector/v1/bills/close
- :warning: the 'Bills/items/AssociatedAccountData/items/Discriminator' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'BillCompanyData' enum value to the 'Bills/items/AssociatedAccountData/items/Discriminator' response property for the response status '200'
- :warning: added the new 'BillCustomerData' enum value to the 'Bills/items/AssociatedAccountData/items/Discriminator' response property for the response status '200'
-  the response optional property 'Bills/items/AssociatedAccountData/items/Discriminator' became not read-only for the status '200'
-  removed '#/components/schemas/BillAssigneeDataDiscriminator' from the 'Bills/items/AssociatedAccountData/items/Discriminator' response property 'anyOf' list for the response status '200'
-  the response property 'Bills/items/AssociatedAccountData/items/Discriminator' became required for the status '200'


## POST /api/connector/v1/bills/getAll
- :warning: the 'Bills/items/AssociatedAccountData/items/Discriminator' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'BillCompanyData' enum value to the 'Bills/items/AssociatedAccountData/items/Discriminator' response property for the response status '200'
- :warning: added the new 'BillCustomerData' enum value to the 'Bills/items/AssociatedAccountData/items/Discriminator' response property for the response status '200'
-  the response optional property 'Bills/items/AssociatedAccountData/items/Discriminator' became not read-only for the status '200'
-  removed '#/components/schemas/BillAssigneeDataDiscriminator' from the 'Bills/items/AssociatedAccountData/items/Discriminator' response property 'anyOf' list for the response status '200'
-  the response property 'Bills/items/AssociatedAccountData/items/Discriminator' became required for the status '200'


## POST /api/connector/v1/bills/update
- :warning: the 'Bills/items/AssociatedAccountData/items/Discriminator' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'BillCompanyData' enum value to the 'Bills/items/AssociatedAccountData/items/Discriminator' response property for the response status '200'
- :warning: added the new 'BillCustomerData' enum value to the 'Bills/items/AssociatedAccountData/items/Discriminator' response property for the response status '200'
-  the response optional property 'Bills/items/AssociatedAccountData/items/Discriminator' became not read-only for the status '200'
-  removed '#/components/schemas/BillAssigneeDataDiscriminator' from the 'Bills/items/AssociatedAccountData/items/Discriminator' response property 'anyOf' list for the response status '200'
-  the response property 'Bills/items/AssociatedAccountData/items/Discriminator' became required for the status '200'


## POST /api/connector/v1/commands/getAllActive
- :warning: the 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'BillCompanyData' enum value to the 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' response property for the response status '200'
- :warning: added the new 'BillCustomerData' enum value to the 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' response property for the response status '200'
-  the response optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' became not read-only for the status '200'
-  removed '#/components/schemas/BillAssigneeDataDiscriminator' from the 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' response property 'anyOf' list for the response status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' became required for the status '200'


## POST /api/connector/v1/commands/getAllByIds
- :warning: the 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'BillCompanyData' enum value to the 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' response property for the response status '200'
- :warning: added the new 'BillCustomerData' enum value to the 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' response property for the response status '200'
-  the response optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' became not read-only for the status '200'
-  removed '#/components/schemas/BillAssigneeDataDiscriminator' from the 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' response property 'anyOf' list for the response status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/Discriminator' became required for the status '200'


## POST /api/connector/v1/fiscalMachineCommands/getAll
- :warning: the 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/AssociatedAccountsData/items/Discriminator' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/Owner/allOf[subschema #1: Associated account bill data]/Discriminator' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'BillCompanyData' enum value to the 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/AssociatedAccountsData/items/Discriminator' response property for the response status '200'
- :warning: added the new 'BillCompanyData' enum value to the 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/Owner/allOf[subschema #1: Associated account bill data]/Discriminator' response property for the response status '200'
- :warning: added the new 'BillCustomerData' enum value to the 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/AssociatedAccountsData/items/Discriminator' response property for the response status '200'
- :warning: added the new 'BillCustomerData' enum value to the 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/Owner/allOf[subschema #1: Associated account bill data]/Discriminator' response property for the response status '200'
-  the response optional property 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/AssociatedAccountsData/items/Discriminator' became not read-only for the status '200'
-  the response optional property 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/Owner/allOf[subschema #1: Associated account bill data]/Discriminator' became not read-only for the status '200'
-  removed '#/components/schemas/BillAssigneeDataDiscriminator' from the 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/AssociatedAccountsData/items/Discriminator' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/BillAssigneeDataDiscriminator' from the 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/Owner/allOf[subschema #1: Associated account bill data]/Discriminator' response property 'anyOf' list for the response status '200'
-  the response property 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/AssociatedAccountsData/items/Discriminator' became required for the status '200'
-  the response property 'Commands/items/Bill/allOf[subschema #1: Bill (ver 2025-06-23)]/Owner/allOf[subschema #1: Associated account bill data]/Discriminator' became required for the status '200'


## POST /api/connector/v1/payments/getAll
- :warning: the 'Payments/items/AccountType' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'Company' enum value to the 'Payments/items/AccountType' response property for the response status '200'
- :warning: added the new 'Customer' enum value to the 'Payments/items/AccountType' response property for the response status '200'
-  removed '#/components/schemas/AccountType' from the 'Payments/items/AccountType' response property 'anyOf' list for the response status '200'
-  the response property 'Payments/items/AccountType' became required for the status '200'


## POST /api/connector/v1/voucherCodes/add
- :warning: the 'VoucherCodes/items/ActivityState' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added '#/components/schemas/ActivityStateEnum' to the 'VoucherCodes/items/ActivityState' response property 'allOf' list for the response status '200'
-  the response property 'VoucherCodes/items/ActivityState' became required for the status '200'
-  the response property 'VoucherCodes/items/Id' became required for the status '200'
-  the response property 'VoucherCodes/items/IsActive' became required for the status '200'
-  the response property 'VoucherCodes/items/VoucherId' became required for the status '200'


## POST /api/connector/v1/voucherCodes/getAll
- :warning: the 'VoucherCodes/items/ActivityState' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added '#/components/schemas/ActivityStateEnum' to the 'VoucherCodes/items/ActivityState' response property 'allOf' list for the response status '200'
-  the response property 'VoucherCodes/items/ActivityState' became required for the status '200'
-  the response property 'VoucherCodes/items/Id' became required for the status '200'
-  the response property 'VoucherCodes/items/IsActive' became required for the status '200'
-  the response property 'VoucherCodes/items/VoucherId' became required for the status '200'


## POST /api/connector/v1/vouchers/add
-  added '#/components/schemas/ActivityStateEnum' to the 'Vouchers/items/ActivityState' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/ActivityState' from the 'Vouchers/items/ActivityState' response property 'anyOf' list for the response status '200'
-  the response property 'Vouchers/items/ActivityState' became required for the status '200'


## POST /api/connector/v1/vouchers/getAll
- :warning: the 'VoucherCodes/items/ActivityState' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added '#/components/schemas/ActivityStateEnum' to the 'VoucherCodes/items/ActivityState' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/ActivityStateEnum' to the 'Vouchers/items/ActivityState' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/ActivityState' from the 'Vouchers/items/ActivityState' response property 'anyOf' list for the response status '200'
-  the response property 'VoucherCodes/items/ActivityState' became required for the status '200'
-  the response property 'VoucherCodes/items/Id' became required for the status '200'
-  the response property 'VoucherCodes/items/IsActive' became required for the status '200'
-  the response property 'VoucherCodes/items/VoucherId' became required for the status '200'
-  the response property 'Vouchers/items/ActivityState' became required for the status '200'


## POST /api/connector/v1/vouchers/update
-  added '#/components/schemas/ActivityStateEnum' to the 'Vouchers/items/ActivityState' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/ActivityState' from the 'Vouchers/items/ActivityState' response property 'anyOf' list for the response status '200'
-  the response property 'Vouchers/items/ActivityState' became required for the status '200'



# 2025-08-13


## POST /api/connector/v1/payments/getAll
-  added the optional property 'Payments/items/PaymentOrigin' to the response with the '200' status



# 2025-08-07


## POST /api/connector/v1/loyaltyMemberships/add
-  added the new optional request property 'LoyaltyMemberships/items/MembershipNumber'
-  added the optional property 'LoyaltyMemberships/items/MembershipNumber' to the response with the '200' status


## POST /api/connector/v1/loyaltyMemberships/getAll
-  added the new optional request property 'MembershipNumbers'
-  added the optional property 'LoyaltyMemberships/items/MembershipNumber' to the response with the '200' status


## POST /api/connector/v1/loyaltyMemberships/update
-  added the new optional request property 'LoyaltyMembershipUpdates/items/MembershipNumber'
-  added the optional property 'LoyaltyMemberships/items/MembershipNumber' to the response with the '200' status



# 2025-08-06


## POST /api/connector/v1/preauthorizations/getAllByCustomers
- :warning: added the new 'Cancelled' enum value to the 'Preauthorizations/items/State' response property for the response status '200'
- :warning: added the new 'Chargeable' enum value to the 'Preauthorizations/items/State' response property for the response status '200'
- :warning: added the new 'Charged' enum value to the 'Preauthorizations/items/State' response property for the response status '200'
- :warning: added the new 'Expired' enum value to the 'Preauthorizations/items/State' response property for the response status '200'
- :warning: added the new 'Failed' enum value to the 'Preauthorizations/items/State' response property for the response status '200'
- :warning: added the new 'Pending' enum value to the 'Preauthorizations/items/State' response property for the response status '200'
-  added the optional property 'Preauthorizations/items/ReservationId' to the response with the '200' status
-  the response property 'Preauthorizations' became required for the status '200'
-  the response property 'Preauthorizations/items/Amount' became required for the status '200'
-  the response property 'Preauthorizations/items/CreditCardId' became required for the status '200'
-  the response property 'Preauthorizations/items/Id' became required for the status '200'
-  the response property 'Preauthorizations/items/State' became required for the status '200'


## POST /api/connector/v1/taxEnvironments/getAll
- :warning: removed the optional property 'TaxRates' from the response with the '200' status
- :warning: removed the optional property 'Taxations' from the response with the '200' status
-  the response property 'TaxEnvironments' became required for the status '200'
-  the response property 'TaxEnvironments/items/Code' became required for the status '200'
-  the response property 'TaxEnvironments/items/CountryCode' became required for the status '200'
-  the response property 'TaxEnvironments/items/TaxationCodes' became required for the status '200'


## POST /api/connector/v1/taxations/getAll
-  the response property 'TaxRates' became required for the status '200'
-  the response property 'TaxRates/items/Code' became required for the status '200'
-  the response property 'TaxRates/items/Strategy' became required for the status '200'
-  the response property 'TaxRates/items/Strategy/Value/oneOf[subschema #1: RelativeTaxRateStrategy -> subschema #1: Relative tax rate strategy data]/Value' became required for the status '200'
-  the response property 'TaxRates/items/Strategy/Value/oneOf[subschema #2: FlatTaxRateStrategy -> subschema #2: Flat tax rate strategy data]/CurrencyCode' became required for the status '200'
-  the response property 'TaxRates/items/Strategy/Value/oneOf[subschema #2: FlatTaxRateStrategy -> subschema #2: Flat tax rate strategy data]/Value' became required for the status '200'
-  the response property 'TaxRates/items/Strategy/Value/oneOf[subschema #3: DependentTaxRateStrategy -> subschema #3: Dependent tax rate strategy data]/BaseTaxationCodes' became required for the status '200'
-  the response property 'TaxRates/items/Strategy/Value/oneOf[subschema #3: DependentTaxRateStrategy -> subschema #3: Dependent tax rate strategy data]/Value' became required for the status '200'
-  the response property 'TaxRates/items/TaxationCode' became required for the status '200'
-  the response property 'Taxations' became required for the status '200'
-  the response property 'Taxations/items/Code' became required for the status '200'
-  the response property 'Taxations/items/LocalName' became required for the status '200'
-  the response property 'Taxations/items/Name' became required for the status '200'



# 2025-08-05


## POST /api/connector/v1/outletBills/add
- :warning: request property 'Bills/items/Items/items/Type' was restricted to a list of enum values
- :warning: the request property 'Bills/items/Items/items/Type' became not nullable
- :warning: the request property 'Bills/items/Items/items/Type' became required
- :warning: removed the request property 'Bills/items/Items/items/AccountingCategory'
- :warning: removed the request property 'Bills/items/Items/items/UnitCost'
-  added the new 'NonRevenue' enum value to the request property 'Bills/items/Items/items/Type'
-  added the new 'Payment' enum value to the request property 'Bills/items/Items/items/Type'
-  added the new 'Revenue' enum value to the request property 'Bills/items/Items/items/Type'
-  the response property 'OutletBillIds' became required for the status '200'



# 2025-08-01


## POST /api/connector/v1/loyaltyMemberships/update
-  added the new optional request property 'LoyaltyMembershipUpdates/items/ProviderMembershipId'


## POST /api/connector/v1/productCategories/getAll
- :warning: the request property 'ServiceIds' became not nullable
- :warning: the request property 'ServiceIds' became required
-  the response property 'ProductCategories/items/Descriptions' became required for the status '200'
-  the response property 'ProductCategories/items/ShortNames' became required for the status '200'
-  added the required property 'ProductCategories/items/EnterpriseId' to the response with the '200' status



# 2025-07-31


## POST /api/connector/v1/languages/getAll
-  the response property 'Languages' became required for the status '200'
-  the response property 'Languages/items/Code' became required for the status '200'
-  the response property 'Languages/items/EnglishName' became required for the status '200'
-  the response property 'Languages/items/LocalName' became required for the status '200'


## POST /api/connector/v1/languages/getTexts
-  the response property 'LanguageTexts' became required for the status '200'
-  the response property 'LanguageTexts/items/LanguageCode' became required for the status '200'
-  the response property 'LanguageTexts/items/Texts' became required for the status '200'



# 2025-07-25


## POST /api/connector/v1/rates/add
- :warning: added '#/components/schemas/BaseRatePricingParametersWithOccupancyAdjustments' to the 'Rates/items/Pricing/allOf[subschema #1: Rate add pricing data parameters]/BaseRatePricing' request property 'allOf' list
- :warning: removed '#/components/schemas/BaseRatePricingParameters' from the 'Rates/items/Pricing/allOf[subschema #1: Rate add pricing data parameters]/BaseRatePricing' request property 'allOf' list


## POST /api/connector/v1/reservations/add
- :warning: removed '#/components/schemas/ServiceOrderState' from the 'Reservations/items/State' request property 'anyOf' list
-  added '#/components/schemas/ServiceOrderStateOld' to the 'Reservations/items/State' request property 'anyOf' list


## POST /api/connector/v1/reservations/price
- :warning: removed '#/components/schemas/ServiceOrderState' from the 'Reservations/items/State' request property 'anyOf' list
-  added '#/components/schemas/ServiceOrderStateOld' to the 'Reservations/items/State' request property 'anyOf' list



# 2025-07-24


## POST /api/connector/v1/exports/add
- :warning: added the new 'LedgerEntry' enum value to the 'Export/allOf[subschema #1: Export]/EntityType' response property for the response status '200'
-  added the new 'LedgerEntry' enum value to the request property 'EntityType'


## POST /api/connector/v1/exports/getAll
- :warning: added the new 'LedgerEntry' enum value to the 'Exports/items/EntityType' response property for the response status '200'



# 2025-07-15


## POST /api/connector/v1/fiscalMachineCommands/getAll
-  the response property 'Commands' became required for the status '200'



# 2025-07-10


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'PL_NP' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'PL_ZW' enum value to the 'OrderItems/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/products/getAll
- :warning: added the new 'PL_NP' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'PL_NP' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'PL_ZW' enum value to the 'CustomerProducts/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'PL_ZW' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/add
- :warning: added the new 'PL_NP' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'PL_ZW' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/getAll
- :warning: added the new 'PL_NP' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'PL_ZW' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/rates/set
- :warning: added the new 'PL_NP' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'PL_ZW' enum value to the 'Rates/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'PL_NP' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'PL_ZW' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'PL_NP' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'
- :warning: added the new 'PL_ZW' enum value to the 'Products/items/TaxExemptionReason/allOf[subschema #1: Tax exemption reason type]/' response property for the response status '200'



# 2025-07-05


## POST /api/connector/v1/loyaltyTiers/add
- :warning: removed the optional property 'Cursor' from the response with the '200' status


## POST /api/connector/v1/loyaltyTiers/getAll
- :warning: the request property 'Limitation' became not nullable
- :warning: the request property 'Limitation' became required


## POST /api/connector/v1/loyaltyTiers/update
- :warning: removed the optional property 'Cursor' from the response with the '200' status



# 2025-07-04


## POST /api/connector/v1/accountNotes/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/accountNotes/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/accountNotes/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/accountNotes/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/accountingCategories/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/accountingItems/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/accountingItems/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/accounts/addFile
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/accounts/merge
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/accounts/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/addresses/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/addresses/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/addresses/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/addresses/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/ageCategories/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/availabilityAdjustments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/availabilityBlocks/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/availabilityBlocks/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/availabilityBlocks/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/availabilityBlocks/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/billingAutomations/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/billingAutomations/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/billingAutomations/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/billingAutomations/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/billingAutomations/updateAssignments
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/bills/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/bills/close
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/bills/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/bills/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/bills/getPdf
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/bills/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/businessSegments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/cancellationPolicies/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/cancellationPolicies/getByRates
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/cancellationPolicies/getByReservations
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/cashierTransactions/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/cashiers/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/commands/addKeyCutter
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/commands/addPaymentTerminal
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/commands/addPrinter
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/commands/getAllActive
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/commands/getAllByIds
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/commands/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/companies/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/companies/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/companies/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/companies/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/companionships/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/companyContracts/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/companyContracts/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/companyContracts/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/companyContracts/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/configuration/get
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/counters/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/countries/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/creditCards/addTokenized
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/creditCards/charge
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/creditCards/disable
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/creditCards/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/creditCards/getAllByCustomers
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/creditCards/getAllByIds
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/currencies/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/customers/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/customers/addFile
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/customers/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/customers/getOpenItems
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/customers/merge
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/customers/search
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/customers/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/departments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/devices/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/enterprises/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/exchangeRates/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/exports/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/exports/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/fiscalMachineCommands/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/identityDocuments/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/identityDocuments/clear
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/identityDocuments/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/identityDocuments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/identityDocuments/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/images/getUrls
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/languages/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/languages/getTexts
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/ledgerBalances/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyMemberships/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyMemberships/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyMemberships/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyMemberships/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyPrograms/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyPrograms/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyPrograms/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyPrograms/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyTiers/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyTiers/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyTiers/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/loyaltyTiers/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/messageThreads/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/messageThreads/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/messages/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/messages/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/orderItems/cancel
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/orderItems/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/orders/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/outletBills/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/outletItems/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/outlets/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/paymentPlans/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/paymentRequests/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/paymentRequests/cancel
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/paymentRequests/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/payments/addAlternative
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/payments/addCreditCard
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/payments/addExternal
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/payments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/payments/refund
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/preauthorizations/getAllByCustomers
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/productCategories/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/productServiceOrders/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/products/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/products/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/products/getPricing
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/products/updatePrice
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/rateGroups/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/rates/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/rates/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/rates/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/rates/getPricing
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/rates/set
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/rates/updateCapacityOffset
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/rates/updatePrice
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservationGroups/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/addCompanion
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/addProduct
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/cancel
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/confirm
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/deleteCompanion
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/getAll/2023-06-06
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/getAllItems
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/getChannelManagerDetails
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/price
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/process
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/start
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/updateCustomer
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/reservations/updateInterval
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceAccessTokens/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceAccessTokens/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceAccessTokens/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceAccessTokens/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceBlocks/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceBlocks/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceBlocks/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceCategories/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceCategoryAssignments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceCategoryImageAssignments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceFeatureAssignments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resourceFeatures/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resources/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resources/getOccupancyState
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/resources/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/restrictions/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/restrictions/clear
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '409' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/restrictions/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/restrictions/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/restrictions/set
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '409' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/routingRules/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/routingRules/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/routingRules/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/routingRules/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/rules/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/serviceOrderNotes/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/serviceOrderNotes/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/serviceOrderNotes/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/serviceOrderNotes/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/serviceOverbookingLimits/clear
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/serviceOverbookingLimits/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/serviceOverbookingLimits/set
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/services/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/services/getAvailability
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/services/getAvailability/2024-01-22
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/services/updateAvailability
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/sourceAssignments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/sourceAssignments/getAll/2024-09-20
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/sources/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/tasks/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/tasks/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/taxEnvironments/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/taxations/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/voucherCodes/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/voucherCodes/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/voucherCodes/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/vouchers/add
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/vouchers/delete
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/vouchers/getAll
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status


## POST /api/connector/v1/vouchers/update
-  added the optional property 'RequestId' to the response with the '204' status
-  added the optional property 'RequestId' to the response with the '400' status
-  added the optional property 'RequestId' to the response with the '401' status
-  added the optional property 'RequestId' to the response with the '403' status
-  added the optional property 'RequestId' to the response with the '408' status
-  added the optional property 'RequestId' to the response with the '429' status
-  added the optional property 'RequestId' to the response with the '500' status



# 2025-07-03


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'AllowanceDiscount' enum value to the 'OrderItems/items/Data/allOf[subschema #1: Order item data]/Discriminator/allOf[subschema #1: Order item data discriminator]/' response property for the response status '200'
- :warning: added the new 'AllowanceProfits' enum value to the 'OrderItems/items/Data/allOf[subschema #1: Order item data]/Discriminator/allOf[subschema #1: Order item data discriminator]/' response property for the response status '200'
-  added the optional property 'OrderItems/items/Data/allOf[subschema #1: Order item data]/AllowanceDiscount' to the response with the '200' status
-  added the optional property 'OrderItems/items/Data/allOf[subschema #1: Order item data]/AllowanceProfits' to the response with the '200' status
-  added the optional property 'OrderItems/items/Data/allOf[subschema #1: Order item data]/Product/allOf[subschema #1: Product data]/ProductType' to the response with the '200' status



# 2025-07-02


## POST /api/connector/v1/fiscalMachineCommands/getAll
-  endpoint added



# 2025-06-27


## POST /api/connector/v1/bills/add
-  added the required property 'Bills/items/AccountType' to the response with the '200' status


## POST /api/connector/v1/bills/close
-  added the required property 'Bills/items/AccountType' to the response with the '200' status


## POST /api/connector/v1/bills/getAll
-  added the required property 'Bills/items/AccountType' to the response with the '200' status


## POST /api/connector/v1/bills/update
-  added the required property 'Bills/items/AccountType' to the response with the '200' status


## POST /api/connector/v1/commands/getAllActive
-  added the required property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AccountType' to the response with the '200' status


## POST /api/connector/v1/commands/getAllByIds
-  added the required property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AccountType' to the response with the '200' status



# 2025-06-26


## POST /api/connector/v1/paymentPlans/add
-  added the new optional request property 'PaymentRequest/allOf[subschema #1: PaymentPlanPaymentRequest]/PaymentRequestType'



# 2025-06-24


## POST /api/connector/v1/rates/add
- :warning: added '#/components/schemas/RateAddPricingDataParameters' to the 'Rates/items/Pricing' request property 'allOf' list
- :warning: removed '#/components/schemas/RatePricingDataParameters' from the 'Rates/items/Pricing' request property 'allOf' list


## POST /api/connector/v1/rates/set
- :warning: added '#/components/schemas/RateSetPricingDataParameters' to the 'Rates/items/Pricing' request property 'allOf' list
- :warning: removed '#/components/schemas/RatePricingDataParameters' from the 'Rates/items/Pricing' request property 'allOf' list


## POST /api/connector/v1/resourceBlocks/getAll
-  added the new optional request property 'ActivityStates'
-  the request property 'Extent' became nullable
-  the request property 'Extent' became optional



# 2025-06-20


## POST /api/connector/v1/companionships/getAll
- :warning: added the new 'GuestPhotoConsent' enum value to the 'Customers/items/Options/items/' response property for the response status '200'
- :warning: added the new 'IdPhotosConsent' enum value to the 'Customers/items/Options/items/' response property for the response status '200'


## POST /api/connector/v1/customers/add
- :warning: added the new 'GuestPhotoConsent' enum value to the 'Options/items/' response property for the response status '200'
- :warning: added the new 'IdPhotosConsent' enum value to the 'Options/items/' response property for the response status '200'
-  added the new 'GuestPhotoConsent' enum value to the request property 'Options/items/'
-  added the new 'IdPhotosConsent' enum value to the request property 'Options/items/'


## POST /api/connector/v1/customers/getAll
- :warning: added the new 'GuestPhotoConsent' enum value to the 'Customers/items/Options/items/' response property for the response status '200'
- :warning: added the new 'IdPhotosConsent' enum value to the 'Customers/items/Options/items/' response property for the response status '200'


## POST /api/connector/v1/customers/search
- :warning: added the new 'GuestPhotoConsent' enum value to the 'Customers/items/Customer/allOf[subschema #1: Customer]/Options/items/' response property for the response status '200'
- :warning: added the new 'IdPhotosConsent' enum value to the 'Customers/items/Customer/allOf[subschema #1: Customer]/Options/items/' response property for the response status '200'


## POST /api/connector/v1/customers/update
- :warning: added the new 'GuestPhotoConsent' enum value to the 'Options/items/' response property for the response status '200'
- :warning: added the new 'IdPhotosConsent' enum value to the 'Options/items/' response property for the response status '200'
-  added the new 'GuestPhotoConsent' enum value to the request property 'Options/items/'
-  added the new 'IdPhotosConsent' enum value to the request property 'Options/items/'


## POST /api/connector/v1/rates/updateCapacityOffset
-  endpoint added


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'GuestPhotoConsent' enum value to the 'Customers/items/Options/items/' response property for the response status '200'
- :warning: added the new 'IdPhotosConsent' enum value to the 'Customers/items/Options/items/' response property for the response status '200'


## POST /api/connector/v1/reservations/getChannelManagerDetails
-  added the optional property 'ChannelManagerDetails/items/ChannelManagerGroupNumber' to the response with the '200' status


## POST /api/connector/v1/reservations/update
- :warning: added the new 'GuestPhotoConsent' enum value to the 'Customers/items/Options/items/' response property for the response status '200'
- :warning: added the new 'IdPhotosConsent' enum value to the 'Customers/items/Options/items/' response property for the response status '200'


## POST /api/connector/v1/resourceBlocks/add
-  added the optional property 'ResourceBlocks/items/DeletedUtc' to the response with the '200' status


## POST /api/connector/v1/resourceBlocks/getAll
-  added the optional property 'ResourceBlocks/items/DeletedUtc' to the response with the '200' status



# 2025-06-17


## POST /api/connector/v1/reservations/getAll/2023-06-06
-  added the new optional request property 'PartnerCompanyIds'
-  added the new optional request property 'TravelAgencyIds'



# 2025-06-12


## POST /api/connector/v1/configuration/get
-  added the optional property 'IsIdentityDocumentNumberRequired' to the response with the '200' status



# 2025-06-07


## GET /api/distribution/integrations/expedia/{hotelCode}
- :warning: api path removed without deprecation



# 2025-06-06


## POST /api/connector/v1/configuration/get
-  added the required property 'Enterprise/allOf[subschema #1: Enterprise]/ChainName' to the response with the '200' status


## POST /api/connector/v1/enterprises/getAll
-  added the required property 'Enterprises/items/ChainName' to the response with the '200' status



# 2025-06-05


## POST /api/connector/v1/accountingItems/getAll
- :warning: removed the optional property 'OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'PaymentItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'PaymentItems/items/Data/value' from the response with the '200' status
-  added the optional property 'OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'PaymentItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'PaymentItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/accountingItems/update
- :warning: removed the optional property 'OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'PaymentItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'PaymentItems/items/Data/value' from the response with the '200' status
-  added the optional property 'OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'PaymentItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'PaymentItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/bills/add
- :warning: removed the optional property 'Bills/items/AssigneeData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/AssigneeData/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OwnerData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OwnerData/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/PaymentItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/PaymentItems/items/Data/value' from the response with the '200' status
-  added the optional property 'Bills/items/AssigneeData/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/AssigneeData/Value' to the response with the '200' status
-  added the optional property 'Bills/items/OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/Value' to the response with the '200' status
-  added the optional property 'Bills/items/PaymentItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/PaymentItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/bills/close
- :warning: removed the optional property 'Bills/items/AssigneeData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/AssigneeData/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OwnerData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OwnerData/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/PaymentItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/PaymentItems/items/Data/value' from the response with the '200' status
-  added the optional property 'Bills/items/AssigneeData/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/AssigneeData/Value' to the response with the '200' status
-  added the optional property 'Bills/items/OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/Value' to the response with the '200' status
-  added the optional property 'Bills/items/PaymentItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/PaymentItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/bills/getAll
- :warning: removed the optional property 'Bills/items/AssigneeData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/AssigneeData/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OwnerData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OwnerData/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/PaymentItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/PaymentItems/items/Data/value' from the response with the '200' status
-  added the optional property 'Bills/items/AssigneeData/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/AssigneeData/Value' to the response with the '200' status
-  added the optional property 'Bills/items/OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/Value' to the response with the '200' status
-  added the optional property 'Bills/items/PaymentItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/PaymentItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/bills/getPdf
- :warning: removed the optional property 'Result/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Result/value' from the response with the '200' status
-  added the optional property 'Result/Discriminator' to the response with the '200' status
-  added the optional property 'Result/Value' to the response with the '200' status


## POST /api/connector/v1/bills/update
- :warning: removed the optional property 'Bills/items/AssigneeData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/AssigneeData/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OwnerData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/OwnerData/value' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/PaymentItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Bills/items/PaymentItems/items/Data/value' from the response with the '200' status
-  added the optional property 'Bills/items/AssigneeData/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/AssigneeData/Value' to the response with the '200' status
-  added the optional property 'Bills/items/OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/Value' to the response with the '200' status
-  added the optional property 'Bills/items/PaymentItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Bills/items/PaymentItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/commands/getAllActive
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/value' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/value' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/value' from the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/Discriminator' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/Value' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/Discriminator' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/Value' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/commands/getAllByIds
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/value' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/value' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/value' from the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/Discriminator' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/Value' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/Discriminator' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/Value' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/PaymentItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/configuration/get
- :warning: removed the optional property 'Service/allOf[subschema #1: Service]/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Service/allOf[subschema #1: Service]/Data/value' from the response with the '200' status
-  added the optional property 'Service/allOf[subschema #1: Service]/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Service/allOf[subschema #1: Service]/Data/Value' to the response with the '200' status


## POST /api/connector/v1/customers/getOpenItems
- :warning: removed the optional property 'Customers/items/OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Customers/items/OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Customers/items/PaymentItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Customers/items/PaymentItems/items/Data/value' from the response with the '200' status
-  added the optional property 'Customers/items/OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Customers/items/OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'Customers/items/PaymentItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Customers/items/PaymentItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/products/getAll
- :warning: removed the optional property 'CustomerProducts/items/Pricing/discriminator' from the response with the '200' status
- :warning: removed the optional property 'CustomerProducts/items/Pricing/value' from the response with the '200' status
- :warning: removed the optional property 'Products/items/Pricing/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Products/items/Pricing/value' from the response with the '200' status
-  added the optional property 'CustomerProducts/items/Pricing/Discriminator' to the response with the '200' status
-  added the optional property 'CustomerProducts/items/Pricing/Value' to the response with the '200' status
-  added the optional property 'Products/items/Pricing/Discriminator' to the response with the '200' status
-  added the optional property 'Products/items/Pricing/Value' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
- :warning: removed the optional property 'OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Products/items/Pricing/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Products/items/Pricing/value' from the response with the '200' status
- :warning: removed the optional property 'Resources/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Resources/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Services/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Services/items/Data/value' from the response with the '200' status
-  added the optional property 'OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'Products/items/Pricing/Discriminator' to the response with the '200' status
-  added the optional property 'Products/items/Pricing/Value' to the response with the '200' status
-  added the optional property 'Resources/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Resources/items/Data/Value' to the response with the '200' status
-  added the optional property 'Services/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Services/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/reservations/getAllItems
- :warning: removed the optional property 'Reservations/items/OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Reservations/items/OrderItems/items/Data/value' from the response with the '200' status
-  added the optional property 'Reservations/items/OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Reservations/items/OrderItems/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/reservations/update
- :warning: removed the optional property 'OrderItems/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'OrderItems/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Products/items/Pricing/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Products/items/Pricing/value' from the response with the '200' status
- :warning: removed the optional property 'Resources/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Resources/items/Data/value' from the response with the '200' status
- :warning: removed the optional property 'Services/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Services/items/Data/value' from the response with the '200' status
-  added the optional property 'OrderItems/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'OrderItems/items/Data/Value' to the response with the '200' status
-  added the optional property 'Products/items/Pricing/Discriminator' to the response with the '200' status
-  added the optional property 'Products/items/Pricing/Value' to the response with the '200' status
-  added the optional property 'Resources/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Resources/items/Data/Value' to the response with the '200' status
-  added the optional property 'Services/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Services/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/resources/getAll
- :warning: removed the optional property 'Resources/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Resources/items/Data/value' from the response with the '200' status
-  added the optional property 'Resources/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Resources/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/resources/update
- :warning: removed the request property 'ResourceUpdates/items/Data/discriminator'
- :warning: removed the request property 'ResourceUpdates/items/Data/value'
-  added the new optional request property 'ResourceUpdates/items/Data/Discriminator'
-  added the new optional request property 'ResourceUpdates/items/Data/Value'


## POST /api/connector/v1/rules/getAll
- :warning: removed the optional property 'RuleActions/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'RuleActions/items/Data/value' from the response with the '200' status
-  added the optional property 'RuleActions/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'RuleActions/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/services/getAll
- :warning: removed the optional property 'Services/items/Data/discriminator' from the response with the '200' status
- :warning: removed the optional property 'Services/items/Data/value' from the response with the '200' status
-  added the optional property 'Services/items/Data/Discriminator' to the response with the '200' status
-  added the optional property 'Services/items/Data/Value' to the response with the '200' status


## POST /api/connector/v1/taxEnvironments/getAll
- :warning: removed the optional property 'TaxRates/items/Strategy/discriminator' from the response with the '200' status
- :warning: removed the optional property 'TaxRates/items/Strategy/value' from the response with the '200' status
-  added the optional property 'TaxRates/items/Strategy/Discriminator' to the response with the '200' status
-  added the optional property 'TaxRates/items/Strategy/Value' to the response with the '200' status


## POST /api/connector/v1/taxations/getAll
- :warning: removed the optional property 'TaxRates/items/Strategy/discriminator' from the response with the '200' status
- :warning: removed the optional property 'TaxRates/items/Strategy/value' from the response with the '200' status
-  added the optional property 'TaxRates/items/Strategy/Discriminator' to the response with the '200' status
-  added the optional property 'TaxRates/items/Strategy/Value' to the response with the '200' status



# 2025-06-04


## GET /api/distribution/integrations/expedia/{hotelCode}
-  endpoint added



# 2025-06-03


## POST /api/connector/v1/bills/add
-  added the optional property 'Bills/items/AssigneeData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Bills/items/AssociatedAccountData/items/BillCustomerData/allOf[subschema #1: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status


## POST /api/connector/v1/bills/close
-  added the optional property 'Bills/items/AssigneeData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Bills/items/AssociatedAccountData/items/BillCustomerData/allOf[subschema #1: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status


## POST /api/connector/v1/bills/getAll
-  added the optional property 'Bills/items/AssigneeData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Bills/items/AssociatedAccountData/items/BillCustomerData/allOf[subschema #1: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status


## POST /api/connector/v1/bills/update
-  added the optional property 'Bills/items/AssigneeData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Bills/items/AssociatedAccountData/items/BillCustomerData/allOf[subschema #1: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Bills/items/OwnerData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status


## POST /api/connector/v1/commands/getAllActive
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/BillCustomerData/allOf[subschema #1: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status


## POST /api/connector/v1/commands/getAllByIds
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssigneeData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/AssociatedAccountData/items/BillCustomerData/allOf[subschema #1: Bill customer data]/TaxIdentifier' to the response with the '200' status
-  added the optional property 'Commands/items/Data/oneOf[subschema #4: Fiscal machine command data]/Bill/allOf[subschema #1: Bill]/OwnerData/value/oneOf[subschema #2: Bill customer data]/TaxIdentifier' to the response with the '200' status


## POST /api/connector/v1/loyaltyMemberships/add
- :warning: added '#/components/schemas/LoyaltyMembershipStateEnum' to the 'LoyaltyMemberships/items/State' request property 'allOf' list
- :warning: removed '#/components/schemas/LoyaltyMembershipState' from the 'LoyaltyMemberships/items/State' request property 'anyOf' list
- :warning: the 'LoyaltyMemberships/items/State' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added '#/components/schemas/LoyaltyMembershipStateEnum' to the 'LoyaltyMemberships/items/State' response property 'allOf' list for the response status '200'
-  the response property 'LoyaltyMemberships/items/CreatorProfile' became required for the status '200'
-  the response property 'LoyaltyMemberships/items/UpdaterProfile' became required for the status '200'
-  removed the 'Canceled' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'Declined' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'Enrolled' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'New' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'Pending' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'


## POST /api/connector/v1/loyaltyMemberships/getAll
- :warning: the 'LoyaltyMemberships/items/State' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added '#/components/schemas/LoyaltyMembershipStateEnum' to the 'LoyaltyMemberships/items/State' response property 'allOf' list for the response status '200'
-  the response property 'LoyaltyMemberships/items/CreatorProfile' became required for the status '200'
-  the response property 'LoyaltyMemberships/items/UpdaterProfile' became required for the status '200'
-  removed the 'Canceled' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'Declined' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'Enrolled' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'New' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'Pending' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'


## POST /api/connector/v1/loyaltyMemberships/update
- :warning: added '#/components/schemas/LoyaltyMembershipStateUpdateValue' to the 'LoyaltyMembershipUpdates/items/State' request property 'allOf' list
- :warning: removed '#/components/schemas/LoyaltyMembershipState' from the 'LoyaltyMembershipUpdates/items/State' request property 'anyOf' list
- :warning: the 'LoyaltyMemberships/items/State' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: removed '#/components/schemas/StringUpdateValue' from the 'LoyaltyMembershipUpdates/items/State' request property 'allOf' list
-  added '#/components/schemas/LoyaltyMembershipStateEnum' to the 'LoyaltyMemberships/items/State' response property 'allOf' list for the response status '200'
-  the response property 'LoyaltyMemberships/items/CreatorProfile' became required for the status '200'
-  the response property 'LoyaltyMemberships/items/UpdaterProfile' became required for the status '200'
-  removed the 'Canceled' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'Declined' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'Enrolled' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'New' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'
-  removed the 'Pending' enum value from the 'LoyaltyMemberships/items/State' response property for the response status '200'



# 2025-05-29


## POST /api/connector/v1/availabilityBlocks/add
-  added the new optional request property 'AvailabilityBlocks/items/PurchaseOrderNumber'
-  added the optional property 'AvailabilityBlocks/items/PurchaseOrderNumber' to the response with the '200' status


## POST /api/connector/v1/availabilityBlocks/getAll
-  added the optional property 'AvailabilityBlocks/items/PurchaseOrderNumber' to the response with the '200' status


## POST /api/connector/v1/availabilityBlocks/update
-  added the new optional request property 'AvailabilityBlocks/items/PurchaseOrderNumber'
-  added the optional property 'AvailabilityBlocks/items/PurchaseOrderNumber' to the response with the '200' status


## POST /api/connector/v1/loyaltyMemberships/add
-  added the optional property 'LoyaltyMemberships/items/ProviderMembershipId' to the response with the '200' status


## POST /api/connector/v1/loyaltyMemberships/getAll
-  added the new optional request property 'ProviderMembershipIds'
-  added the optional property 'LoyaltyMemberships/items/ProviderMembershipId' to the response with the '200' status


## POST /api/connector/v1/loyaltyMemberships/update
-  added the optional property 'LoyaltyMemberships/items/ProviderMembershipId' to the response with the '200' status



# 2025-05-27


## POST /api/connector/v1/products/getAll
-  added the optional property 'CustomerProducts/items/Classifications/allOf[subschema #1: Product classifications]/Fee' to the response with the '200' status
-  added the optional property 'Products/items/Classifications/allOf[subschema #1: Product classifications]/Fee' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Products/items/Classifications/allOf[subschema #1: Product classifications]/Fee' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'Products/items/Classifications/allOf[subschema #1: Product classifications]/Fee' to the response with the '200' status



# 2025-05-22


## POST /api/connector/v1/paymentPlans/add
-  endpoint added



# 2025-05-21


## POST /api/connector/v1/billingAutomations/update
- :warning: removed the required property 'AccessToken' from the response with the '200' status
- :warning: removed the required property 'BillingAutomationUpdates' from the response with the '200' status
- :warning: removed the required property 'Client' from the response with the '200' status
- :warning: removed the required property 'ClientToken' from the response with the '200' status
- :warning: removed the optional property 'EnterpriseId' from the response with the '200' status
-  added the optional property 'BillingAutomations' to the response with the '200' status


## POST /api/connector/v1/companionships/getAll
-  added the required property 'Customers/items/CreatorProfileId' to the response with the '200' status
-  added the required property 'Customers/items/UpdaterProfileId' to the response with the '200' status


## POST /api/connector/v1/customers/add
-  added the required property 'CreatorProfileId' to the response with the '200' status
-  added the required property 'UpdaterProfileId' to the response with the '200' status


## POST /api/connector/v1/customers/getAll
-  added the required property 'Customers/items/CreatorProfileId' to the response with the '200' status
-  added the required property 'Customers/items/UpdaterProfileId' to the response with the '200' status


## POST /api/connector/v1/customers/search
-  added the required property 'Customers/items/Customer/allOf[subschema #1: Customer]/CreatorProfileId' to the response with the '200' status
-  added the required property 'Customers/items/Customer/allOf[subschema #1: Customer]/UpdaterProfileId' to the response with the '200' status


## POST /api/connector/v1/customers/update
-  added the required property 'CreatorProfileId' to the response with the '200' status
-  added the required property 'UpdaterProfileId' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the required property 'Customers/items/CreatorProfileId' to the response with the '200' status
-  added the required property 'Customers/items/UpdaterProfileId' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the required property 'Customers/items/CreatorProfileId' to the response with the '200' status
-  added the required property 'Customers/items/UpdaterProfileId' to the response with the '200' status



# 2025-05-20


## POST /api/connector/v1/rates/add
-  added the required property 'Rates/items/IsDefault' to the response with the '200' status


## POST /api/connector/v1/rates/getAll
-  added the required property 'Rates/items/IsDefault' to the response with the '200' status


## POST /api/connector/v1/rates/set
-  added the required property 'Rates/items/IsDefault' to the response with the '200' status



# 2025-05-03


## POST /api/connector/v1/configuration/get
-  added the optional property 'Enterprise/allOf[subschema #1: Enterprise]/HoldingKey' to the response with the '200' status


## POST /api/connector/v1/enterprises/getAll
-  added the optional property 'Enterprises/items/HoldingKey' to the response with the '200' status



# 2025-04-11


## POST /api/connector/v1/ledgerBalances/getAll
- :warning: added the new 'NonRevenue' enum value to the 'LedgerBalances/items/LedgerType/allOf[subschema #1: Accounting ledger type]/' response property for the response status '200'
-  added the new 'NonRevenue' enum value to the request property 'LedgerTypes/items/'


## GET /assets/images/{fileName}
- :warning: api path removed without deprecation


## GET /rms/{path}
- :warning: api path removed without deprecation



# 2025-04-09


## POST /api/connector/v1/commands/addKeyCutter
-  the response property 'CommandId' became required for the status '200'


## POST /api/connector/v1/commands/addPaymentTerminal
- :warning: added '#/components/schemas/PaymentTerminalCommandTypeEnum' to the 'Type' request property 'allOf' list
- :warning: the request property 'Amount' became not nullable
- :warning: the request property 'Amount' became required
- :warning: removed the enum value 'Payment' of the request property 'Type'
- :warning: removed the enum value 'Preauthorization' of the request property 'Type'
- :warning: the 'Type' request property type/format changed from 'string'/'' to ''/''
-  the response property 'CommandId' became required for the status '200'


## POST /api/connector/v1/commands/addPrinter
-  the response property 'CommandId' became required for the status '200'


## POST /api/connector/v1/commands/getAllActive
- :warning: the 'Commands/items/CreatedUtc' response's property type/format changed from 'string'/'' to 'string'/'date-time' for status '200'
- :warning: the 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/EndUtc' response's property type/format changed from 'string'/'' to 'string'/'date-time' for status '200'
- :warning: the 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/StartUtc' response's property type/format changed from 'string'/'' to 'string'/'date-time' for status '200'
- :warning: the 'Commands/items/State' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData -> subschema #1: Payment terminal command data]/PayworksData' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/ExternalRequestIdentifier' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/KeyMode' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/Password' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/UserName' from the response with the '200' status
-  added '#/components/schemas/BillFiscalMachineData' to the 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/BillFiscalMachineData' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/BillFiscalMachinePayloadData' to the 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/PayloadData' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/DeviceCommandCreator' to the 'Commands/items/Creator' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/DeviceCommandStateEnum' to the 'Commands/items/State' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/Coproduct' from the 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/BillFiscalMachineData' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/Coproduct' from the 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/PayloadData' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/User' from the 'Commands/items/Creator' response property 'allOf' list for the response status '200'
-  the response property 'Commands' became required for the status '200'
-  the response property 'Commands/items/CreatedUtc' became required for the status '200'
-  the response property 'Commands/items/Data' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData -> subschema #1: Payment terminal command data]/Amount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData -> subschema #1: Payment terminal command data]/PaymentTerminalId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/CopyCount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/FileData' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/FileType' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/PrinterDriverName' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/PrinterName' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/PrinterPortName' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/EndUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/KeyCount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/LastName' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/LockIds' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/StartUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/Bill' became required for the status '200'
-  the response property 'Commands/items/Device' became required for the status '200'
-  the response property 'Commands/items/Id' became required for the status '200'
-  the response property 'Commands/items/State' became required for the status '200'


## POST /api/connector/v1/commands/getAllByIds
- :warning: the 'Commands/items/CreatedUtc' response's property type/format changed from 'string'/'' to 'string'/'date-time' for status '200'
- :warning: the 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/EndUtc' response's property type/format changed from 'string'/'' to 'string'/'date-time' for status '200'
- :warning: the 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/StartUtc' response's property type/format changed from 'string'/'' to 'string'/'date-time' for status '200'
- :warning: the 'Commands/items/State' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData -> subschema #1: Payment terminal command data]/PayworksData' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/ExternalRequestIdentifier' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/KeyMode' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/Password' from the response with the '200' status
- :warning: removed the optional property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/UserName' from the response with the '200' status
-  added '#/components/schemas/BillFiscalMachineData' to the 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/BillFiscalMachineData' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/BillFiscalMachinePayloadData' to the 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/PayloadData' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/DeviceCommandCreator' to the 'Commands/items/Creator' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/DeviceCommandStateEnum' to the 'Commands/items/State' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/Coproduct' from the 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/BillFiscalMachineData' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/Coproduct' from the 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/PayloadData' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/User' from the 'Commands/items/Creator' response property 'allOf' list for the response status '200'
-  the response property 'Commands' became required for the status '200'
-  the response property 'Commands/items/CreatedUtc' became required for the status '200'
-  the response property 'Commands/items/Data' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData -> subschema #1: Payment terminal command data]/Amount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData -> subschema #1: Payment terminal command data]/PaymentTerminalId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/CopyCount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/FileData' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/FileType' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/PrinterDriverName' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/PrinterName' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData -> subschema #2: Printer command data]/PrinterPortName' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/EndUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/KeyCount' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/LastName' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/LockIds' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData -> subschema #3: Key cutter command data]/StartUtc' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData -> subschema #4: Fiscal machine command data]/Bill' became required for the status '200'
-  the response property 'Commands/items/Device' became required for the status '200'
-  the response property 'Commands/items/Id' became required for the status '200'
-  the response property 'Commands/items/State' became required for the status '200'


## POST /api/connector/v1/commands/update
- :warning: added '#/components/schemas/DeviceCommandStateEnum' to the 'State' request property 'allOf' list
- :warning: removed the enum value 'Cancelled' of the request property 'State'
- :warning: removed the enum value 'Error' of the request property 'State'
- :warning: removed the enum value 'Pending' of the request property 'State'
- :warning: removed the enum value 'Processed' of the request property 'State'
- :warning: removed the enum value 'Processing' of the request property 'State'
- :warning: removed the enum value 'Received' of the request property 'State'
- :warning: the 'State' request property type/format changed from 'string'/'' to ''/''
- :warning: removed the request property 'ExternalRequestIdentifier'



# 2025-04-04


## POST /api/connector/v1/companyContracts/getAll
-  added the new optional request property 'ActivityStates'



# 2025-04-01


## POST /api/connector/v1/availabilityAdjustments/getAll
- :warning: the response property 'AvailabilityAdjustments/items/FirstTimeUnitReleaseUtc' became nullable for the status '200'
- :warning: the response property 'AvailabilityAdjustments/items/FirstTimeUnitReleaseUtc' became optional for the status '200'
- :warning: the 'AvailabilityAdjustments/items/FirstTimeUnitReleaseUtc' response property's minLength was decreased from '1' to '0' for the response status '200'


## POST /api/connector/v1/availabilityBlocks/getAll
- :warning: the response property 'Adjustments/items/FirstTimeUnitReleaseUtc' became nullable for the status '200'
- :warning: the response property 'Adjustments/items/FirstTimeUnitReleaseUtc' became optional for the status '200'
- :warning: the 'Adjustments/items/FirstTimeUnitReleaseUtc' response property's minLength was decreased from '1' to '0' for the response status '200'


## POST /api/connector/v1/creditCards/disable
-  api tag 'Credit cards' added
-  api tag 'Payments' removed


## GET /assets/images/{fileName}
-  endpoint added


## GET /rms/{path}
-  endpoint added



# 2025-03-29


## POST /api/connector/v1/commands/getAllActive
- :warning: added '#/components/schemas/PaymentTerminalCommandData, #/components/schemas/PrinterCommandData, #/components/schemas/KeyCutterCommandData, #/components/schemas/FiscalMachineCommandData, #/components/schemas/PassportScannerCommandData' to the 'Commands/items/Data' response property 'oneOf' list for the response status '200'
-  removed '#/components/schemas/DeviceCommandData' from the 'Commands/items/Data' response property 'allOf' list for the response status '200'
-  removed 'subschema #1: PaymentTerminalCommandData, subschema #2: PrinterCommandData, subschema #3: KeyCutterCommandData, subschema #4: FiscalMachineCommandData, subschema #5: PassportScannerCommandData' from the 'Commands/items/Data' response property 'oneOf' list for the response status '200'


## POST /api/connector/v1/commands/getAllByIds
- :warning: added '#/components/schemas/PaymentTerminalCommandData, #/components/schemas/PrinterCommandData, #/components/schemas/KeyCutterCommandData, #/components/schemas/FiscalMachineCommandData, #/components/schemas/PassportScannerCommandData' to the 'Commands/items/Data' response property 'oneOf' list for the response status '200'
-  removed '#/components/schemas/DeviceCommandData' from the 'Commands/items/Data' response property 'allOf' list for the response status '200'
-  removed 'subschema #1: PaymentTerminalCommandData, subschema #2: PrinterCommandData, subschema #3: KeyCutterCommandData, subschema #4: FiscalMachineCommandData, subschema #5: PassportScannerCommandData' from the 'Commands/items/Data' response property 'oneOf' list for the response status '200'


## POST /api/connector/v1/reservations/getAll/2023-06-06
-  added the new optional request property 'ChannelNumbers'



# 2025-03-27


## POST /api/connector/v1/billingAutomations/add
-  endpoint added


## POST /api/connector/v1/billingAutomations/delete
-  endpoint added


## POST /api/connector/v1/billingAutomations/getAll
-  endpoint added


## POST /api/connector/v1/billingAutomations/update
-  endpoint added


## POST /api/connector/v1/billingAutomations/updateAssignments
-  endpoint added



# 2025-03-21


## POST /api/connector/v1/reservations/getChannelManagerDetails
-  the response property 'ChannelManagerDetails/items/CreatedUtc' became required for the status '200'



# 2025-03-19


## DELETE /api/rms-proxy/v1/{proxyPath}
- :warning: api path removed without deprecation


## GET /api/rms-proxy/v1/{proxyPath}
- :warning: api path removed without deprecation


## OPTIONS /api/rms-proxy/v1/{proxyPath}
- :warning: api path removed without deprecation


## POST /api/rms-proxy/v1/{proxyPath}
- :warning: api path removed without deprecation


## PUT /api/rms-proxy/v1/{proxyPath}
- :warning: api path removed without deprecation



# 2025-03-18


## POST /api/connector/v1/reservations/getChannelManagerDetails
-  added the optional property 'ChannelManagerDetails/items/ChannelManagerName' to the response with the '200' status
-  added the optional property 'ChannelManagerDetails/items/ChannelManagerNumber' to the response with the '200' status
-  added the optional property 'ChannelManagerDetails/items/ChannelNumber' to the response with the '200' status
-  added the optional property 'ChannelManagerDetails/items/CreatedUtc' to the response with the '200' status



# 2025-03-15


## DELETE /api/rms-proxy/v1/{proxyPath}
-  endpoint added


## GET /api/rms-proxy/v1/{proxyPath}
-  endpoint added


## OPTIONS /api/rms-proxy/v1/{proxyPath}
-  endpoint added


## POST /api/rms-proxy/v1/{proxyPath}
-  endpoint added


## PUT /api/rms-proxy/v1/{proxyPath}
-  endpoint added



# 2025-03-14


## POST /api/connector/v1/rates/add
- :warning: added '#/components/schemas/RatePricingDataParameters' to the 'Rates/items/Pricing' request property 'allOf' list
- :warning: removed '#/components/schemas/RateAddPricingDataParameters' from the 'Rates/items/Pricing' request property 'allOf' list


## POST /api/connector/v1/rates/set
- :warning: added '#/components/schemas/RatePricingDataParameters' to the 'Rates/items/Pricing' request property 'allOf' list
- :warning: removed '#/components/schemas/RateSetPricingDataParameters' from the 'Rates/items/Pricing' request property 'allOf' list
- :warning: removed the request property 'Rates/items/AccountingCategoryId'
- :warning: removed the request property 'Rates/items/BusinessSegmentId'
- :warning: removed the request property 'Rates/items/ExternalNames'
- :warning: removed the request property 'Rates/items/ShortNames'
-  the request property 'Rates/items/RateGroupId' became nullable
-  the request property 'Rates/items/RateGroupId' became optional
-  the 'Rates/items/RateGroupId' request property's minLength was decreased from '1' to '0'



# 2025-03-06


## POST /api/connector/v1/cashierTransactions/getAll
- :warning: removed the request property 'EndUtc'
- :warning: removed the request property 'StartUtc'
-  the response property 'CashierTransactions' became required for the status '200'
-  the response property 'CashierTransactions/items/Amount' became required for the status '200'
-  the response property 'CashierTransactions/items/CashierId' became required for the status '200'
-  the response property 'CashierTransactions/items/CreatedUtc' became required for the status '200'
-  the response property 'CashierTransactions/items/EnterpriseId' became required for the status '200'
-  the response property 'CashierTransactions/items/Id' became required for the status '200'
-  the response property 'CashierTransactions/items/Number' became required for the status '200'



# 2025-03-01


## POST /api/connector/v1/orderItems/getAll
-  added the new optional request property 'AccountIds'



# 2025-02-28


## POST /api/connector/v1/availabilityAdjustments/getAll
-  added the required property 'AvailabilityAdjustments/items/FirstTimeUnitReleaseUtc' to the response with the '200' status


## POST /api/connector/v1/availabilityBlocks/getAll
-  added the required property 'Adjustments/items/FirstTimeUnitReleaseUtc' to the response with the '200' status


## POST /api/connector/v1/customers/update
- :warning: added '#/components/schemas/SexEnum' to the 'Sex' request property 'allOf' list
- :warning: added '#/components/schemas/Title' to the 'Title' request property 'allOf' list
- :warning: removed '#/components/schemas/Sex' from the 'Sex' request property 'anyOf' list
- :warning: removed '#/components/schemas/Title' from the 'Title' request property 'anyOf' list



# 2025-02-27


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'AllowanceBreakage' enum value to the 'OrderItems/items/Type/allOf[subschema #1: Order item type]/' response property for the response status '200'
- :warning: added the new 'AllowanceContraBreakage' enum value to the 'OrderItems/items/Type/allOf[subschema #1: Order item type]/' response property for the response status '200'
-  added the new 'AllowanceBreakage' enum value to the request property 'Types/items/'
-  added the new 'AllowanceContraBreakage' enum value to the request property 'Types/items/'



# 2025-02-25


## POST /api/connector/v1/reservations/getAll/2023-06-06
-  added the new optional request property 'ActualEndUtc'


## POST /api/connector/v1/resources/getOccupancyState
-  endpoint added



# 2025-02-12


## POST /api/connector/v1/creditCards/disable
-  endpoint added



# 2025-02-06


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'SpecialRequest' enum value to the 'Notes/items/Type/allOf[subschema #1: Service order note type]/' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'SpecialRequest' enum value to the 'Notes/items/Type/allOf[subschema #1: Service order note type]/' response property for the response status '200'


## POST /api/connector/v1/serviceOrderNotes/add
- :warning: added the new 'SpecialRequest' enum value to the 'ServiceOrderNotes/items/Type/allOf[subschema #1: Service order note type]/' response property for the response status '200'


## POST /api/connector/v1/serviceOrderNotes/getAll
- :warning: added the new 'SpecialRequest' enum value to the 'ServiceOrderNotes/items/Type/allOf[subschema #1: Service order note type]/' response property for the response status '200'
-  added the new optional request property 'Types'


## POST /api/connector/v1/serviceOrderNotes/update
- :warning: added the new 'SpecialRequest' enum value to the 'ServiceOrderNotes/items/Type/allOf[subschema #1: Service order note type]/' response property for the response status '200'



# 2025-02-05


## POST /api/connector/v1/orderItems/getAll
-  added the optional property 'OrderItems/items/TaxExemptionLegalReference' to the response with the '200' status
-  added the optional property 'OrderItems/items/TaxExemptionReason' to the response with the '200' status


## POST /api/connector/v1/products/getAll
-  added the optional property 'CustomerProducts/items/TaxExemptionLegalReference' to the response with the '200' status
-  added the optional property 'CustomerProducts/items/TaxExemptionReason' to the response with the '200' status
-  added the optional property 'Products/items/TaxExemptionLegalReference' to the response with the '200' status
-  added the optional property 'Products/items/TaxExemptionReason' to the response with the '200' status


## POST /api/connector/v1/rates/add
-  added the optional property 'Rates/items/TaxExemptionLegalReference' to the response with the '200' status
-  added the optional property 'Rates/items/TaxExemptionReason' to the response with the '200' status


## POST /api/connector/v1/rates/getAll
-  added the optional property 'Rates/items/TaxExemptionLegalReference' to the response with the '200' status
-  added the optional property 'Rates/items/TaxExemptionReason' to the response with the '200' status


## POST /api/connector/v1/rates/set
-  added the optional property 'Rates/items/TaxExemptionLegalReference' to the response with the '200' status
-  added the optional property 'Rates/items/TaxExemptionReason' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Products/items/TaxExemptionLegalReference' to the response with the '200' status
-  added the optional property 'Products/items/TaxExemptionReason' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the optional property 'Products/items/TaxExemptionLegalReference' to the response with the '200' status
-  added the optional property 'Products/items/TaxExemptionReason' to the response with the '200' status



# 2025-02-04


## POST /api/connector/v1/rates/add
- :warning: the request property 'Rates/items/Pricing/allOf[subschema #1: Rate pricing data parameters -> subschema #1: Add rate pricing data parameters]/DependentRatePricing/allOf[subschema #1: Dependent rate pricing parameters]/BaseRateId' became required
- :warning: the 'Rates/items/Pricing/allOf[subschema #1: Rate pricing data parameters -> subschema #1: Add rate pricing data parameters]/DependentRatePricing/allOf[subschema #1: Dependent rate pricing parameters]/BaseRateId' request property's minLength was increased from '0' to '1'
- :warning: the 'Rates/items/RateGroupId' request property's minLength was increased from '0' to '1'
- :warning: the 'Rates/items/ServiceId' request property's minLength was increased from '0' to '1'
- :warning: the 'Rates/items/Pricing/allOf[subschema #1: Rate pricing data parameters -> subschema #1: Add rate pricing data parameters]/DependentRatePricing/allOf[subschema #1: Dependent rate pricing parameters]/BaseRateId' request property type/format changed from 'string'/'uuid' to 'string'/''
- :warning: the 'Rates/items/RateGroupId' request property type/format changed from 'string'/'uuid' to 'string'/''
- :warning: the 'Rates/items/ServiceId' request property type/format changed from 'string'/'uuid' to 'string'/''


## POST /api/connector/v1/rates/set
- :warning: the request property 'Rates/items/Pricing/allOf[subschema #1: Rate pricing data parameters -> subschema #1: Set rate pricing parameters]/DependentRatePricing/allOf[subschema #1: Dependent rate pricing parameters]/BaseRateId' became required
- :warning: the 'Rates/items/Pricing/allOf[subschema #1: Rate pricing data parameters -> subschema #1: Set rate pricing parameters]/DependentRatePricing/allOf[subschema #1: Dependent rate pricing parameters]/BaseRateId' request property's minLength was increased from '0' to '1'
- :warning: the 'Rates/items/RateGroupId' request property's minLength was increased from '0' to '1'
- :warning: the 'Rates/items/ServiceId' request property's minLength was increased from '0' to '1'
- :warning: the 'Rates/items/Pricing/allOf[subschema #1: Rate pricing data parameters -> subschema #1: Set rate pricing parameters]/DependentRatePricing/allOf[subschema #1: Dependent rate pricing parameters]/BaseRateId' request property type/format changed from 'string'/'uuid' to 'string'/''
- :warning: the 'Rates/items/RateGroupId' request property type/format changed from 'string'/'uuid' to 'string'/''
- :warning: the 'Rates/items/ServiceId' request property type/format changed from 'string'/'uuid' to 'string'/''



# 2025-02-01


## POST /api/connector/v1/customers/getAll
- :warning: the response property 'Documents' became nullable for the status '200'
- :warning: the response property 'Documents' became optional for the status '200'



# 2025-01-31


## POST /api/connector/v1/rates/add
- :warning: added '#/components/schemas/RateAddPricingDataParameters' to the 'Rates/items/Pricing' request property 'allOf' list
- :warning: removed '#/components/schemas/RatePricingDataParameters' from the 'Rates/items/Pricing' request property 'allOf' list


## POST /api/connector/v1/rates/delete
- :warning: the 'RateIds/items/' request property type/format changed from 'string'/'uuid' to 'string'/''


## POST /api/connector/v1/rates/set
- :warning: added '#/components/schemas/RateSetPricingDataParameters' to the 'Rates/items/Pricing' request property 'allOf' list
- :warning: removed '#/components/schemas/RatePricingDataParameters' from the 'Rates/items/Pricing' request property 'allOf' list
-  the request property 'Rates/items/Pricing' became nullable
-  the request property 'Rates/items/Pricing' became optional



# 2025-01-30


## POST /api/connector/v1/bills/getPdf
-  added the new optional request property 'PdfTemplate'
-  added the new optional request property 'PrintReason'



# 2025-01-29


## POST /api/connector/v1/reservations/getAll/2023-06-06
-  added the new optional request property 'ActualStartUtc'



# 2025-01-28


## POST /api/connector/v1/outletBills/add
- :warning: removed the request property 'IdempotencyKey'



# 2025-01-24


## POST /api/connector/v1/ageCategories/getAll
-  added the optional property 'AgeCategories/items/ExternalIdentifier' to the response with the '200' status


## POST /api/connector/v1/outletBills/add
-  added the new optional request property 'IdempotencyKey'



# 2025-01-22


## POST /api/connector/v1/orderItems/getAll
- :warning: added the new 'AllowanceDiscount' enum value to the 'OrderItems/items/Type/allOf[subschema #1: Order item type]/' response property for the response status '200'
-  added the new 'AllowanceDiscount' enum value to the request property 'Types/items/'



# 2025-01-17


## POST /api/connector/v1/orderItems/cancel
-  endpoint added



# 2025-01-16


## POST /api/connector/v1/availabilityBlocks/update
- :warning: added '#/components/schemas/UpdateValueCurrencyValueOld' to the 'AvailabilityBlocks/items/Budget' request property 'allOf' list
- :warning: removed '#/components/schemas/CurrencyValueOldUpdateValue' from the 'AvailabilityBlocks/items/Budget' request property 'allOf' list



# 2025-01-15


## POST /api/connector/v1/payments/getAll
-  added the new optional request property 'AccountIds'


## POST /api/connector/v1/resourceAccessTokens/update
-  added the new optional request property 'EnterpriseId'
-  added the new optional request property 'ResourceAccessTokenUpdates/items/Value'



# 2025-01-14


## POST /api/connector/v1/reservations/getAll
- :warning: added the new 'Amphitheater' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'ConferenceRoom' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Garden' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'PrivateSpaces' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Restaurant' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Rooftop' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/reservations/update
- :warning: added the new 'Amphitheater' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'ConferenceRoom' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Garden' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'PrivateSpaces' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Restaurant' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Rooftop' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/resourceCategories/getAll
- :warning: added the new 'Amphitheater' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'ConferenceRoom' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Garden' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'PrivateSpaces' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Restaurant' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Rooftop' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/resources/getAll
- :warning: added the new 'Amphitheater' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'ConferenceRoom' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Garden' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'PrivateSpaces' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Restaurant' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Rooftop' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'


## POST /api/connector/v1/restrictions/add
- :warning: added the new 'Amphitheater' enum value to the 'Restrictions/items/Restriction/allOf[subschema #1: Restriction]/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'ConferenceRoom' enum value to the 'Restrictions/items/Restriction/allOf[subschema #1: Restriction]/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'Garden' enum value to the 'Restrictions/items/Restriction/allOf[subschema #1: Restriction]/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'PrivateSpaces' enum value to the 'Restrictions/items/Restriction/allOf[subschema #1: Restriction]/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'Restaurant' enum value to the 'Restrictions/items/Restriction/allOf[subschema #1: Restriction]/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'Rooftop' enum value to the 'Restrictions/items/Restriction/allOf[subschema #1: Restriction]/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
-  added the new 'Amphitheater' enum value to the request property 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition data]/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'ConferenceRoom' enum value to the request property 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition data]/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Garden' enum value to the request property 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition data]/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'PrivateSpaces' enum value to the request property 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition data]/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Restaurant' enum value to the request property 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition data]/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Rooftop' enum value to the request property 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition data]/ResourceCategoryType/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/restrictions/clear
-  added the new 'Amphitheater' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'ConferenceRoom' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Garden' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'PrivateSpaces' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Restaurant' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Rooftop' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/restrictions/getAll
- :warning: added the new 'Amphitheater' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'ConferenceRoom' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'Garden' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'PrivateSpaces' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'Restaurant' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'
- :warning: added the new 'Rooftop' enum value to the 'Restrictions/items/Conditions/allOf[subschema #1: Restriction condition]/ResourceCategoryType/allOf[subschema #1: Resource category type]/' response property for the response status '200'


## POST /api/connector/v1/restrictions/set
-  added the new 'Amphitheater' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'ConferenceRoom' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Garden' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'PrivateSpaces' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Restaurant' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'
-  added the new 'Rooftop' enum value to the request property 'Data/items/ResourceCategoryType/allOf[subschema #1: Resource category type]/'


## POST /api/connector/v1/rules/getAll
- :warning: added the new 'Amphitheater' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'ConferenceRoom' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Garden' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'PrivateSpaces' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Restaurant' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'
- :warning: added the new 'Rooftop' enum value to the 'ResourceCategories/items/Type' response property for the response status '200'



# 2025-01-10


## POST /api/connector/v1/companionships/getAll
-  added the optional property 'Customers/items/DriversLicense/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/IdentityCard/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Passport/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Visa/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status


## POST /api/connector/v1/customers/add
-  added the optional property 'DriversLicense/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'IdentityCard/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Passport/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Visa/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status


## POST /api/connector/v1/customers/getAll
-  added the optional property 'Customers/items/DriversLicense/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/IdentityCard/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Passport/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Visa/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Documents/items/IdentityDocumentSupportNumber' to the response with the '200' status


## POST /api/connector/v1/customers/search
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/DriversLicense/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/IdentityCard/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/Passport/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Customer/allOf[subschema #1: Customer]/Visa/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Documents/items/IdentityDocumentSupportNumber' to the response with the '200' status


## POST /api/connector/v1/customers/update
-  added the optional property 'DriversLicense/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'IdentityCard/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Passport/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Visa/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status


## POST /api/connector/v1/enterprises/getAll
-  added the required property 'Enterprises/items/Address' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the optional property 'Customers/items/DriversLicense/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/IdentityCard/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Passport/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Visa/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added '#/components/schemas/OrderNoteTypeEnum' to the 'Notes/items/Type' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/OrderNoteType' from the 'Notes/items/Type' response property 'anyOf' list for the response status '200'


## POST /api/connector/v1/reservations/update
-  added the optional property 'Customers/items/DriversLicense/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/IdentityCard/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Passport/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added the optional property 'Customers/items/Visa/allOf[subschema #1: Identity document]/IdentityDocumentSupportNumber' to the response with the '200' status
-  added '#/components/schemas/OrderNoteTypeEnum' to the 'Notes/items/Type' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/OrderNoteType' from the 'Notes/items/Type' response property 'anyOf' list for the response status '200'


## POST /api/connector/v1/serviceOrderNotes/add
-  added '#/components/schemas/OrderNoteTypeEnum' to the 'ServiceOrderNotes/items/Type' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/OrderNoteType' from the 'ServiceOrderNotes/items/Type' response property 'anyOf' list for the response status '200'


## POST /api/connector/v1/serviceOrderNotes/getAll
-  added '#/components/schemas/OrderNoteTypeEnum' to the 'ServiceOrderNotes/items/Type' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/OrderNoteType' from the 'ServiceOrderNotes/items/Type' response property 'anyOf' list for the response status '200'


## POST /api/connector/v1/serviceOrderNotes/update
-  added '#/components/schemas/OrderNoteTypeEnum' to the 'ServiceOrderNotes/items/Type' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/OrderNoteType' from the 'ServiceOrderNotes/items/Type' response property 'anyOf' list for the response status '200'



# 2025-01-08


## POST /api/connector/v1/reservations/getAll/2023-06-06
-  added the new optional request property 'AvailabilityBlockIds'



# 2025-01-07


## POST /api/connector/v1/cashiers/getAll
-  the response property 'Cashiers' became required for the status '200'


## POST /api/connector/v1/sourceAssignments/getAll/2024-09-20
-  endpoint added



# 2024-12-14


## POST /api/connector/v1/bills/update
- :warning: removed the request property 'BillsUpdates/items/AssociatedAccountId'
- :warning: removed the request property 'BillsUpdates/items/OwnerId'
-  added the new optional request property 'BillsUpdates/items/AccountId'
-  added the new optional request property 'BillsUpdates/items/AssociatedAccountIds'



# 2024-12-12


## POST /api/connector/v1/rates/updatePrice
- :warning: the 'RateId' request property's minLength was increased from '0' to '1'
- :warning: the 'RateId' request property type/format changed from 'string'/'uuid' to 'string'/''
- :warning: removed the request property 'FirstTimeUnitStartUtc'
- :warning: removed the request property 'LastTimeUnitStartUtc'



# 2024-12-10


## POST /api/connector/v1/identityDocuments/add
-  endpoint added


## POST /api/connector/v1/identityDocuments/clear
-  endpoint added


## POST /api/connector/v1/identityDocuments/getAll
-  endpoint added


## POST /api/connector/v1/identityDocuments/update
-  endpoint added


## POST /api/connector/v1/payments/addExternal
- :warning: the request property 'AccountId' became not nullable
- :warning: the request property 'AccountId' became required


## POST /api/connector/v1/payments/getAll
-  the response property 'Payments/items/AccountId' became required for the status '200'
-  the response property 'Payments/items/Amount' became required for the status '200'
-  the response property 'Payments/items/OriginalAmount' became required for the status '200'


## POST /api/connector/v1/payments/refund
-  the response property 'Amount' became required for the status '200'



# 2024-12-07


## POST /api/connector/v1/payments/addAlternative
- :warning: the response property 'NextAction' became nullable for the status '200'
- :warning: the 'NextAction' response's property type/format changed from 'object'/'' to ''/'' for status '200'
- :warning: removed the optional property 'NextAction/discriminator' from the response with the '200' status
- :warning: removed the optional property 'NextAction/value' from the response with the '200' status
-  added '#/components/schemas/NextAction' to the 'NextAction' response property 'allOf' list for the response status '200'
-  the response property 'PaymentId' became required for the status '200'


## POST /api/connector/v1/rates/set
-  endpoint added



# 2024-12-06


## POST /api/connector/v1/routingRules/add
-  added the new optional request property 'RoutingRules/items/AssignmentTargetType'


## POST /api/connector/v1/routingRules/update
-  added the new optional request property 'RoutingRuleUpdates/items/AssignmentTargetType'



# 2024-12-05


## POST /api/connector/v1/availabilityBlocks/add
-  added the required property 'AvailabilityBlocks/items/ReleaseStrategy' to the response with the '200' status


## POST /api/connector/v1/availabilityBlocks/getAll
-  added the required property 'AvailabilityBlocks/items/ReleaseStrategy' to the response with the '200' status
-  added the required property 'Rates/items/IsBaseRate' to the response with the '200' status


## POST /api/connector/v1/availabilityBlocks/update
-  added the required property 'AvailabilityBlocks/items/ReleaseStrategy' to the response with the '200' status


## POST /api/connector/v1/rates/add
-  added the required property 'Rates/items/IsBaseRate' to the response with the '200' status


## POST /api/connector/v1/rates/getAll
-  added the required property 'Rates/items/IsBaseRate' to the response with the '200' status


## POST /api/connector/v1/reservations/getAll
-  added the required property 'Rates/items/IsBaseRate' to the response with the '200' status


## POST /api/connector/v1/reservations/update
-  added the required property 'Rates/items/IsBaseRate' to the response with the '200' status


## POST /api/connector/v1/rules/getAll
-  added the required property 'Rates/items/IsBaseRate' to the response with the '200' status


## POST /api/connector/v1/vouchers/getAll
-  added the required property 'Rates/items/IsBaseRate' to the response with the '200' status



# 2024-12-03


## POST /api/connector/v1/bills/update
-  endpoint added



# 2024-11-30


## POST /api/connector/v1/creditCards/charge
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/Net'
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/Tax'
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/TaxRate'
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/Value'
- :warning: removed the request property 'Category'


## POST /api/connector/v1/payments/addAlternative
- :warning: added '#/components/schemas/AlternativePaymentMethodEnum' to the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/Discriminator' request property 'allOf' list
- :warning: removed '#/components/schemas/AlternativePaymentMethods' from the 'Method' request property 'anyOf' list
- :warning: the request property 'Data' became not nullable
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/Discriminator' became not nullable
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/Ideal/allOf[subschema #1: IdealData -> subschema #1: iDEAL data]/RedirectUrl' became not nullable
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Email' became not nullable
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Iban' became not nullable
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Name' became not nullable
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/RemoteIpAddress' became not nullable
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/UserAgent' became not nullable
- :warning: the request property 'Data' became required
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/Discriminator' became required
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/Ideal/allOf[subschema #1: IdealData -> subschema #1: iDEAL data]/RedirectUrl' became required
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Email' became required
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Iban' became required
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Name' became required
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/RemoteIpAddress' became required
- :warning: the request property 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/UserAgent' became required
- :warning: the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/Ideal/allOf[subschema #1: IdealData -> subschema #1: iDEAL data]/RedirectUrl' request property's minLength was increased from '0' to '1'
- :warning: the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Email' request property's minLength was increased from '0' to '1'
- :warning: the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Iban' request property's minLength was increased from '0' to '1'
- :warning: the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Name' request property's minLength was increased from '0' to '1'
- :warning: the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/RemoteIpAddress' request property's minLength was increased from '0' to '1'
- :warning: the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/UserAgent' request property's minLength was increased from '0' to '1'
- :warning: the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/Discriminator' request property type/format changed from 'string'/'' to ''/''
- :warning: the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/Ideal/allOf[subschema #1: IdealData -> subschema #1: iDEAL data]/RedirectUrl' request property type/format changed from 'string'/'' to 'string'/'uri'
- :warning: the 'Data/allOf[subschema #1: AlternativePaymentsData -> subschema #1: Alternative payment method data]/SepaDirectDebit/allOf[subschema #1: SepaDirectDebitData -> subschema #1: SEPA Direct Debit data]/Email' request property type/format changed from 'string'/'' to 'string'/'email'
-  added '#/components/schemas/AlternativePaymentMethodDeprecated' to the 'Method' request property 'anyOf' list
-  the response property 'NextAction/value/oneOf[subschema #1: NextAction -> subschema #1: Alternative payment next action]/Type' became required for the status '200'
-  the response property 'NextAction/value/oneOf[subschema #1: NextAction -> subschema #1: Alternative payment next action]/Url' became required for the status '200'


## POST /api/connector/v1/payments/addCreditCard
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/Net'
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/Tax'
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/TaxRate'
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/Value'
- :warning: removed the request property 'Category'


## POST /api/connector/v1/payments/addExternal
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/Net'
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/Tax'
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/TaxRate'
- :warning: removed the request property 'Amount/allOf[subschema #1: ExtendedAmountParameters -> subschema #1: Amount value]/Value'
- :warning: removed the request property 'Category'


## POST /api/connector/v1/payments/getAll
- :warning: the response property 'Payments/items/Kind' became nullable for the status '200'
- :warning: the response property 'Payments/items/Kind' became optional for the status '200'
- :warning: the 'Payments/items/AccountingState' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: the 'Payments/items/Data/allOf[subschema #1: Payment data]/Discriminator' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: the 'Payments/items/Kind' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: the 'Payments/items/State' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added '#/components/schemas/AccountingStateEnum' to the 'Payments/items/AccountingState' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/PaymentDataDiscriminatorEnum' to the 'Payments/items/Data/allOf[subschema #1: Payment data]/Discriminator' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/PaymentKindEnum' to the 'Payments/items/Kind' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/PaymentStateEnum' to the 'Payments/items/State' response property 'allOf' list for the response status '200'
-  removed the 'Canceled' enum value from the 'Payments/items/AccountingState' response property for the response status '200'
-  removed the 'Canceled' enum value from the 'Payments/items/State' response property for the response status '200'
-  removed the 'Chargeback' enum value from the 'Payments/items/Kind' response property for the response status '200'
-  removed the 'ChargebackReversal' enum value from the 'Payments/items/Kind' response property for the response status '200'
-  removed the 'Charged' enum value from the 'Payments/items/State' response property for the response status '200'
-  removed the 'Closed' enum value from the 'Payments/items/AccountingState' response property for the response status '200'
-  removed the 'CreditCard' enum value from the 'Payments/items/Data/allOf[subschema #1: Payment data]/Discriminator' response property for the response status '200'
-  removed the 'External' enum value from the 'Payments/items/Data/allOf[subschema #1: Payment data]/Discriminator' response property for the response status '200'
-  removed the 'Failed' enum value from the 'Payments/items/State' response property for the response status '200'
-  removed the 'Ghost' enum value from the 'Payments/items/Data/allOf[subschema #1: Payment data]/Discriminator' response property for the response status '200'
-  removed the 'Inactive' enum value from the 'Payments/items/AccountingState' response property for the response status '200'
-  removed the 'Invoice' enum value from the 'Payments/items/Data/allOf[subschema #1: Payment data]/Discriminator' response property for the response status '200'
-  removed the 'Open' enum value from the 'Payments/items/AccountingState' response property for the response status '200'
-  removed the 'Payment' enum value from the 'Payments/items/Kind' response property for the response status '200'
-  removed the 'Pending' enum value from the 'Payments/items/State' response property for the response status '200'
-  removed the 'Refund' enum value from the 'Payments/items/Kind' response property for the response status '200'
-  removed the 'Verifying' enum value from the 'Payments/items/State' response property for the response status '200'
-  the response required property 'Payments/items/Data/allOf[subschema #1: Payment data]/Discriminator' became read-only for the status '200'


## POST /api/connector/v1/payments/refund
- :warning: the 'Type' response's property type/format changed from 'string'/'' to ''/'' for status '200'
-  added '#/components/schemas/RefundTypeEnum' to the 'Type' response property 'allOf' list for the response status '200'
-  removed the 'AlternativePayment' enum value from the 'Type' response property for the response status '200'
-  removed the 'CreditCardPayment' enum value from the 'Type' response property for the response status '200'



# 2024-11-29


## POST /api/connector/v1/products/updatePrice
-  endpoint added



# 2024-11-27


## POST /api/connector/v1/commands/getAllActive
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status


## POST /api/connector/v1/commands/getAllByIds
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  the response property 'Commands/items/Data/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/CustomerId' became required for the status '200'
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/allOf[#/components/schemas/DeviceCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #1: PaymentTerminalCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #2: PrinterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #3: KeyCutterCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #4: FiscalMachineCommandData]/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountData' to the response with the '200' status
-  added the required property 'Commands/items/Data/oneOf[subschema #5: PassportScannerCommandData]/oneOf[subschema #1: PaymentTerminalCommandData]/AccountId' to the response with the '200' status


## POST /api/connector/v1/vouchers/update
- :warning: added '#/components/schemas/AssignedRateIds' to the 'VoucherUpdates/items/AssignedRateIds' request property 'allOf' list
- :warning: removed '#/components/schemas/GuidIEnumerableUpdateValue' from the 'VoucherUpdates/items/AssignedRateIds' request property 'allOf' list



# 2024-11-26


## POST /api/connector/v1/accountingItems/getAll
- :warning: the 'CreditCardTransactions/items/SettledUtc' response's property type/format changed from 'string'/'' to 'string'/'date-time' for status '200'
-  the response property 'CreditCardTransactions/items/ChargedAmount' became required for the status '200'
-  the response property 'CreditCardTransactions/items/PaymentId' became required for the status '200'


## POST /api/connector/v1/accountingItems/update
- :warning: the 'CreditCardTransactions/items/SettledUtc' response's property type/format changed from 'string'/'' to 'string'/'date-time' for status '200'
-  the response property 'CreditCardTransactions/items/ChargedAmount' became required for the status '200'
-  the response property 'CreditCardTransactions/items/PaymentId' became required for the status '200'


## POST /api/connector/v1/payments/getAll
- :warning: added '#/components/schemas/PaymentDiscriminatorEnum' to the 'Type' request property 'allOf' list
- :warning: removed '#/components/schemas/PaymentDiscriminator' from the 'Type' request property 'anyOf' list
- :warning: the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/CreditCard/allOf[subschema #1: PaymentCreditCardData -> subschema #1: Credit card payment data]/Transaction/allOf[subschema #1: Credit card transaction]/SettledUtc' response's property type/format changed from 'string'/'' to 'string'/'date-time' for status '200'
- :warning: the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/Discriminator' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response's property type/format changed from 'string'/'' to ''/'' for status '200'
- :warning: the 'Payments/items/Kind' response's property type/format changed from ''/'' to 'string'/'' for status '200'
- :warning: added the new 'Chargeback' enum value to the 'Payments/items/Kind' response property for the response status '200'
- :warning: added the new 'ChargebackReversal' enum value to the 'Payments/items/Kind' response property for the response status '200'
- :warning: added the new 'CreditCard' enum value to the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/Discriminator' response property for the response status '200'
- :warning: added the new 'External' enum value to the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/Discriminator' response property for the response status '200'
- :warning: added the new 'Ghost' enum value to the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/Discriminator' response property for the response status '200'
- :warning: added the new 'Invoice' enum value to the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/Discriminator' response property for the response status '200'
- :warning: added the new 'Payment' enum value to the 'Payments/items/Kind' response property for the response status '200'
- :warning: added the new 'Refund' enum value to the 'Payments/items/Kind' response property for the response status '200'
-  the response optional property 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/Discriminator' became not read-only for the status '200'
-  added '#/components/schemas/ExternalPaymentTypeEnum' to the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property 'allOf' list for the response status '200'
-  added '#/components/schemas/PaymentDiscriminatorEnum' to the 'Payments/items/Type' response property 'allOf' list for the response status '200'
-  removed '#/components/schemas/PaymentDataDiscriminator' from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/Discriminator' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/PaymentDiscriminator' from the 'Payments/items/Type' response property 'anyOf' list for the response status '200'
-  removed '#/components/schemas/PaymentKind' from the 'Payments/items/Kind' response property 'anyOf' list for the response status '200'
-  the response property 'Payments/items/CreatedUtc' became required for the status '200'
-  the response property 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/CreditCard/allOf[subschema #1: PaymentCreditCardData -> subschema #1: Credit card payment data]/Transaction/allOf[subschema #1: Credit card transaction]/ChargedAmount' became required for the status '200'
-  the response property 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/CreditCard/allOf[subschema #1: PaymentCreditCardData -> subschema #1: Credit card payment data]/Transaction/allOf[subschema #1: Credit card transaction]/PaymentId' became required for the status '200'
-  the response property 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/Discriminator' became required for the status '200'
-  the response property 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/Ghost/allOf[subschema #1: PaymentGhostData -> subschema #1: Ghost payment data]/OriginalPaymentId' became required for the status '200'
-  the response property 'Payments/items/Kind' became required for the status '200'
-  the response property 'Payments/items/SettlementUtc' became required for the status '200'
-  the response property 'Payments/items/Type' became required for the status '200'
-  the response property 'Payments/items/UpdatedUtc' became required for the status '200'
-  removed the 'Amex' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Bacs' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'BadDebts' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Bancontact' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'BankCharges' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Barter' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'CardCheck' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Cash' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Cheque' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'ChequeVacances' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Commission' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Complimentary' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'CreditCard' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'CrossSettlement' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'DepositCash' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'DepositCheck' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'DepositCreditCard' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'DepositWireTransfer' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'DinersClub' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'DirectDebit' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Discover' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'ExchangeRateDifference' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'ExchangeRoundingDifference' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'GiftCard' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'IDeal' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Invoice' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Jcb' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'LoyaltyCard' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'LoyaltyPoints' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'MasterCard' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'OnlinePayment' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'PayPal' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'PaymentHubRedirection' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'PosDiningAndSpaReward' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Prepayment' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Reka' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Reseller' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Twint' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'UnionPay' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Unspecified' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Visa' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'Voucher' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'
-  removed the 'WireTransfer' enum value from the 'Payments/items/Data/allOf[subschema #1: PaymentData -> subschema #1: Payment data]/External/allOf[subschema #1: PaymentExternalData -> subschema #1: External payment data]/Type' response property for the response status '200'



# 2024-11-22


## POST /api/connector/v1/vouchers/update
-  the 'VoucherUpdates/items/AssignedRateIds' request property's maxLength was increased from '5' to '10'



# 2024-11-20


## POST /api/connector/v1/rates/delete
-  endpoint added


## POST /api/connector/v1/serviceOverbookingLimits/clear
-  endpoint added


## POST /api/connector/v1/serviceOverbookingLimits/getAll
-  endpoint added


## POST /api/connector/v1/serviceOverbookingLimits/set
-  endpoint added



