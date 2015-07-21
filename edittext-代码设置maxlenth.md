```java
EditText mEdit = (EditText)findViewById(R.id.mEdit);
InputFilter[] filters = {new InputFilter.LengthFilter(9)};
mEdit.setFilters(filters);