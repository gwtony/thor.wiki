1、`SELECT <field_key>[,<field_key>,<tag_key>] FROM <measurement_name>[,<measurement_name>]`

2、`SELECT_clause FROM_clause WHERE <conditional_expression> [(AND|OR) <conditional_expression> [...]]`
  * field_key <operator> ['string' | boolean | float | integer]
  * tag_key <operator> ['tag_value']
  * timestamp