A sketch of the features to implement... more advanced ones may extend or reuse simpler ones. Let's keep the *small-increments* approach...

### Mapping/Parsing of columns,values,entities
Even simple column mapping sucks big time in Magento, so it need to be rewritten.

#### Field name mapping
- Ability to change only some field names in a row, leaving the others unchanged
- The original fields may optionally be retained

#### Value mapping
- The value of a field can be mapped through a dictionary of values

#### Value rewriting
- The value of a field can be rewritten with a preg_replace call

#### Value (un)parsing
- The value of a field can be defined with a template string referencing other values available in the export profile (batch row data, container data, action variables and attributes, profile parameters)
- Possibly reuse magento template engine or implement a similar one, with some conditional execution capability
- The referenced field columns can be removed from the row, if desired

#### Entity mapping
- Using one or more fields as filter, select a collection of entities of some defined type satisfying those filters, and add their fields to the row. If more then one entity is found, the row is repeated

### Routing
- Take full advantage of dataflow action `to` and `from` attributes to define different pipelines inside a dataflow profile. This leads to issues managing batch rows (e.g. a profile may need more then one batch)

### Visual editor
- Create a futuristic visual editor in adminhtml for advanced profiles