## Codeunit 11260726 "NC365 Staging Order Events"

`OnBeforeCreateSalesDocument(var StagingOrderHeader: Record "NC365 Staging Order Header"; var Handled: Boolean)`

Raised before creating a BC sales document from a staging order. This can be fully handled in custom code by setting the Handled parameter to true.

***

`OnAfterCreateSalesDocument(var StagingOrderHeader: Record "NC365 Staging Order Header")`

Raised after creating a BC sales document from a staging order.

***

`OnBeforeCreateSalesLine(SalesHeader: Record "Sales Header"; var StagingOrderLine: Record "NC365 Staging Order Line"; var Handled: Boolean)`

Raised before creating a BC sales line from a staging order line. This can be fully handled in custom code by setting the Handled parameter to true.

***

`OnAfterCreateSalesLine(SalesHeader: Record "Sales Header"; var SalesLine: Record "Sales Line"; var StagingOrderLine: Record "NC365 Staging Order Line")`

Raised after creating a BC sales line from a staging order line. 

***

`OnBeforeCreateStagingOrder(SalesOrder: JsonObject; var Handled: Boolean)`

Raised before creating a staging order from a Magento sales order JSON object. This can be fully handled in custom code by setting the Handled parameter to true.

`OnAfterCreateStagingOrder(var StagingOrderHeader: Record "NC365 Staging Order Header"; SalesOrder: JsonObject)`

Raised after creating a staging order from a Magento sales order JSON object.

***

`OnBeforeCreateStagingOrderLine(var StagingOrderHeader: Record "NC365 Staging Order Header"; SalesOrder: JsonObject; SalesOrderItem: JsonObject; var Handled: Boolean)`

Raised before creating a staging order line from a Magento sales order item JSON object. This can be fully handled in custom code by setting the Handled parameter to true.

***

`OnAfterCreateStagingOrderLine(var StagingOrderHeader: Record "NC365 Staging Order Header"; var StagingOrderLine: Record "NC365 Staging Order Line"; SalesOrder: JsonObject; SalesOrderItem: JsonObject)`

Raised after creating a staging order line from a Magento sales order item JSON object.

***

`OnBeforeUpdateStagingOrder(SalesOrder: JsonObject; var Handled: Boolean)`

Raised before updating a Magento sales order. This can be fully handled in custom code by setting the Handled parameter to true.

***

`OnAfterUpdateStagingOrder(var StagingOrderHeader: Record "NC365 Staging Order Header"; SalesOrder: JsonObject)`

Raised after updating a staging order from a Magento sales order JSON object. 

***

`OnBeforeUpdateStagingOrderLine(var StagingOrderHeader: Record "NC365 Staging Order Header"; var StagingOrderLine: Record "NC365 Staging Order Line"; SalesOrder: JsonObject; SalesOrderItem: JsonObject; var Handled: Boolean)`

Raised before updating a Magento sales order item. This can be fully handled in custom code by setting the Handled parameter to true.

***

`OnAfterUpdateStagingOrderLine(var StagingOrderHeader: Record "NC365 Staging Order Header"; var StagingOrderLine: Record "NC365 Staging Order Line"; SalesOrder: JsonObject; SalesOrderItem: JsonObject)`

Raised after updating a staging order line from a Magento sales order item JSON object. 