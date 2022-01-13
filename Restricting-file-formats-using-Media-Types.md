If you want to restrict a Field to only support a certain file type (e.g. PDF), the D7 way to do it was using a File field, which let you specify permitted file extensions and filesize limits.

In D8+, this is best done via a new Media Type (alongside Audio, File, Image and Video). Media acts as an entity wrapper that may contain any number of fields, including file fields, description, metadata etc.

A Media entity by default has one File field attached to it (e.g. `/admin/structure/media/manage/file/fields`), which offers the same controls as the D7 File field method.

Note that new Media types will have no entities saved, so existing files will not be captured.

This Media Type can then be used for individual Fields in Content Types, as a way of providing restricted file management.