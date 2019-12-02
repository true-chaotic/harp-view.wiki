2.1 Abc file ide# ntification
All abc files should have the extension ".abc" (all lower-case) on all platforms.

Comment: Some web-servers only allow a limited selection of file types; in this case a ".txt" extension is the best alternative.

Every abc file should begin with the string %abc. An optional version number may follow on the same line, e.g.

**`%abc-2.1`** - _**Заглавие файла стандарта ABC. Рекомендую интегрировать проверку файла на соответствие стандарту.**_

Version numbers of 2.1 or higher indicate that the abc file is to be interpreted strictly according to the corresponding abc standard; if the version number is missing, the file will be treated under loose interpretation. The version field may also be used to indicate abc versions for individual tunes.

Note for developers: Software should ignore the byte order mark (BOM) if encountered as the first character of the file.

When an abc file is included in a multi-part e-mail, its MIME type must be "text/vnd.abc" (see IANA text/vnd.abc).