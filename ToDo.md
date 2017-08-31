# To Do

The most of the GDO data server functionality is already implemented. However, there are few features which must be done yet. Here is a list of these things.  

*   GRecordset::GetRows - it looks like GeoMedia never calls this method. If needed, the implementation should be simple.
*   Missing data types - PostGIS GDO does not recognize or correctly interprets all the PostgreSQL data types. Some special data types will probably be never supported.
*   Unsuported database languages - PostGIS GDO currently supports only UTF-8 as the database language (which is the default).