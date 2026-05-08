# Shopify Functions & GraphQL

**Source:** `PARKS-PROJECT/Readmi.md`

Shopify Functions + Admin GraphQL for discounts, metafields, and delivery customization.

## Project Init
```bash
shopify app init                    # Select "extension-only app"
shopify app generate extension      # Select: UI Extensions | Functions
```

## Connect UI Extension to Function
```toml
[extensions.input.variables]
namespace = "$app"
key = "function-configuration"

[extensions.ui]
handle = "ui-discount-new-script-s31"
```

## GraphQL — Get Function ID
```graphql
query {
  shopifyFunctions(first: 25) {
    nodes { id app { title } apiType title }
  }
}
```

## GraphQL — Create Automatic Discount
```graphql
mutation {
  discountAutomaticAppCreate(
    automaticAppDiscount: {
      title: "PARKS GWP"
      combinesWith: { orderDiscounts: true, productDiscounts: true, shippingDiscounts: true }
      startsAt: "2024-06-01T00:00:00Z"
      functionId: "ceca8c24-e01b-481f-824a-977cfbb9a012"
      discountClasses: [PRODUCT, ORDER, SHIPPING]
    }
  ) { automaticAppDiscount { discountId title } userErrors { field message } }
}
```

## GraphQL — Create Metafield Definition
```graphql
mutation {
  metafieldDefinitionCreate(definition: {
    name: "GWP configuration"
    namespace: "$app"
    key: "gwp-s31"
    type: "json"
    ownerType: DISCOUNT
    access: { admin: MERCHANT_READ_WRITE, storefront: NONE }
  }) { createdDefinition { id name namespace key } userErrors { field message } }
}
```

## GraphQL — Get Metafields
```graphql
query {
  metafieldDefinitions(first: 25) {
    nodes { id name namespace key ownerType access { admin storefront } }
  }
}
```

## GraphQL — Delete Metafield Definition
```graphql
mutation {
  metafieldDefinitionDelete(id: "gid://shopify/MetafieldDefinition/1234567890") {
    deletedId userErrors { field message }
  }
}
```

## Delivery Customization
```graphql
mutation {
  deliveryCustomizationCreate(deliveryCustomization: {
    title: "Loyalty Activist Shipping Rename"
    enabled: true
    functionId: "019db19f-a77d-790b-952b-317d9976cd63"
  }) { deliveryCustomization { id title enabled functionId } userErrors { field message } }
}
```

## Required Scopes (toml)
```
scopes = "read_customers, write_customers, read_discounts, write_discounts, read_orders, write_orders, read_shipping, write_shipping, read_delivery_customizations, write_delivery_customizations"
```

## Deploy
```bash
shopify app config link
shopify app deploy
```
