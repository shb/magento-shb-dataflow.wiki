### Export newsletter subscribers to table in remote db.

```xml
<action type="shb_dataflow/convert_adapter_entity" method="load">
  <var name="model">newsletter/subscriber</var>
  <var name="filter">
    <map name="subscriber_status">1</map>
  </var>
</action>
<action type="shb_dataflow/convert_parser_entity" method="unparse">
  <var name="model">newsletter/subscriber</var>
</action>
<action type="dataflow/convert_mapper_column" method="map">
  <var name="map">
    <map name="subscriber_email">email</map>
    <map name="subscriber_confirm_code">md5</map>
  </var>
  <var name="_only_specified">true</var>
</action>
<action type="shb_dataflow/convert_adapter_db_table" method="save" to="db_newsletter">
  <var name="table">mails</var>
  <var name="id">email</var>
</action>
<action type="dataflow/convert_adapter_zend_db" method="save" name="db_newsletter">
  <var name="host">***</var>
  <var name="username">***</var>
  <var name="password">***</var>
  <var name="dbname">db_newsletter</var>
</action>
```