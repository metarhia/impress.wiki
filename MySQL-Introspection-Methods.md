Methods: primary, foreign, constraints, fields, databases, tables, tableInfo, indexes, processes, globalVariables, globalStatus, users

```js
connection.primary('Language', function(err, primary) {
	console.dir({primary:primary});
	/* Example:
		primary: {
			Table: 'language',
			Non_unique: 0,
			Key_name: 'PRIMARY',
			Seq_in_index: 1,
			Column_name: 'LanguageId',
			Collation: 'A',
			Cardinality: 9,
			Sub_part: null,
			Packed: null,
			Null: '',
			Index_type: 'BTREE',
			Comment: '',
			Index_comment: ''
		}
	*/
});

connection.foreign('TemplateCaption', function(err, foreign) {
	console.dir({foreign:foreign});
	/* Example:
		foreign: {
			fkTemplateCaptionLanguage: {
				CONSTRAINT_NAME: 'fkTemplateCaptionLanguage',
				COLUMN_NAME: 'LanguageId',
				ORDINAL_POSITION: 1,
				POSITION_IN_UNIQUE_CONSTRAINT: 1,
				REFERENCED_TABLE_NAME: 'language',
				REFERENCED_COLUMN_NAME: 'LanguageId' }, 
			fkTemplateCaptionTemplate: {
				CONSTRAINT_NAME: 'fkTemplateCaptionTemplate',
				COLUMN_NAME: 'TemplateId',
				ORDINAL_POSITION: 1,
				POSITION_IN_UNIQUE_CONSTRAINT: 1,
				REFERENCED_TABLE_NAME: 'template',
				REFERENCED_COLUMN_NAME: 'TemplateId'
			}
	*/
});

connection.constraints(function(err, constraints) {
    console.dir({constraints:constraints});
    /* Example:
		constraints: {
			fkTemplateCaptionLanguage: {
				CONSTRAINT_NAME: 'fkTemplateCaptionLanguage',
				UNIQUE_CONSTRAINT_NAME: 'PRIMARY',
				REFERENCED_TABLE_NAME: 'Language',
				MATCH_OPTION: 'NONE',
				UPDATE_RULE: 'RESTRICT',
				DELETE_RULE: 'CASCADE' },
			fkTemplateCaptionTemplate: {
				CONSTRAINT_NAME: 'fkTemplateCaptionTemplate',
				UNIQUE_CONSTRAINT_NAME: 'PRIMARY',
				REFERENCED_TABLE_NAME: 'Template',
				MATCH_OPTION: 'NONE',
				UPDATE_RULE: 'RESTRICT',
				DELETE_RULE: 'CASCADE'
			} 
		}
	*/
});

connection.fields('Language', function(err, fields) {
	console.dir({fields:fields});
	/* Example:
		fields: {
			LanguageId: {
				Field: 'LanguageId',
				Type: 'int(10) unsigned',
				Collation: null,
				Null: 'NO',
				Key: 'PRI',
				Default: null,
				Extra: 'auto_increment',
				Privileges: 'select,insert,update,references',
				Comment: 'Id(EN),Код(RU)' },
			LanguageName: {
				Field: 'LanguageName',
				Type: 'varchar(32)',
				Collation: 'utf8_general_ci',
				Null: 'NO',
				Key: 'UNI',
				Default: null,
				Extra: '',
				Privileges: 'select,insert,update,references',
				Comment: 'Name(EN),Имя(RU)'
			}, ...
		}
	*/
});

connection.databases(function(err, databases) {
	console.dir({databases:databases});
	/* Example:
		databases: [ 'information_schema', 'mezha', 'mysql', 'performance_schema', 'test' ]
	*/
});
		
connection.tables(function(err, tables) {
    console.dir({tables:tables});
    /* Example:
		tables: {
			Language: {
				TABLE_NAME: 'Language',
				TABLE_TYPE: 'BASE TABLE',
				ENGINE: 'InnoDB',
				VERSION: 10,
				ROW_FORMAT: 'Compact',
				TABLE_ROWS: 9,
				AVG_ROW_LENGTH: 1820,
				DATA_LENGTH: 16384,
				MAX_DATA_LENGTH: 0,
				INDEX_LENGTH: 49152,
				DATA_FREE: 8388608,
				AUTO_INCREMENT: 10,
				CREATE_TIME: Mon Jul 15 2013 03:06:08 GMT+0300 (Финляндия (лето)),
				UPDATE_TIME: null,
				CHECK_TIME: null,
				TABLE_COLLATION: 'utf8_general_ci',
				CHECKSUM: null,
				CREATE_OPTIONS: '',
				TABLE_COMMENT: '_Language:Languages(EN),Языки(RU)'
			}, ...
		}
	*/
});

connection.tableInfo('Language', function(err, info) {
	console.dir({tableInfo:info});
	/* Example:
		tableInfo: {
			Name: 'language',
			Engine: 'InnoDB',
			Version: 10,
			Row_format: 'Compact',
			Rows: 9,
			Avg_row_length: 1820,
			Data_length: 16384,
			Max_data_length: 0,
			Index_length: 49152,
			Data_free: 9437184,
			Auto_increment: 10,
			Create_time: Mon Jul 15 2013 03:06:08 GMT+0300 (Финляндия (лето)),
			Update_time: null,
			Check_time: null,
			Collation: 'utf8_general_ci',
			Checksum: null,
			Create_options: '',
			Comment: ''
		}
	*/
});

connection.indexes('Language', function(err, info) {
    console.dir({tableInfo:info});
	/* Example:
		indexes: {
			PRIMARY: {
				Table: 'language',
				Non_unique: 0,
				Key_name: 'PRIMARY',
				Seq_in_index: 1,
				Column_name: 'LanguageId',
				Collation: 'A',
				Cardinality: 9,
				Sub_part: null,
				Packed: null,
				Null: '',
				Index_type: 'BTREE',
				Comment: '',
				Index_comment: '' },
			akLanguage: {
				Table: 'language',
				Non_unique: 0,
				Key_name: 'akLanguage',
				Seq_in_index: 1,
				Column_name: 'LanguageName',
				Collation: 'A',
				Cardinality: 9,
				Sub_part: null,
				Packed: null,
				Null: '',
				Index_type: 'BTREE',
				Comment: '',
				Index_comment: ''
			}
		}
	*/
});

connection.processes(function(err, processes) {
    console.dir({processes:processes});
    /* Example:
		processes: [ {
			ID: 62,
			USER: 'mezha',
			HOST: 'localhost:14188',
			DB: 'mezha',
			COMMAND: 'Query',
			TIME: 0,
			STATE: 'executing',
			INFO: 'SELECT * FROM information_schema.PROCESSLIST'
		}, {
			ID: 33,
			USER: 'root',
			HOST: 'localhost:39589',
			DB: null,
			COMMAND: 'Sleep',
			TIME: 1,
			STATE: '',
			INFO: null
		} ]
	*/
});

connection.globalVariables(function(err, globalVariables) {
    console.dir({globalVariables:globalVariables});
    /* Example:
		globalVariables: {
			MAX_PREPARED_STMT_COUNT: '16382',
			MAX_JOIN_SIZE: '18446744073709551615',
			HAVE_CRYPT: 'NO',
			PERFORMANCE_SCHEMA_EVENTS_WAITS_HISTORY_LONG_SIZE: '10000',
			INNODB_VERSION: '5.5.32',
			FLUSH_TIME: '1800',
			MAX_ERROR_COUNT: '64',
			...
		}
	*/
});
		
connection.globalStatus(function(err, globalStatus) {
    console.dir({globalStatus:globalStatus});
    /* Example:
		globalStatus: {
			ABORTED_CLIENTS: '54',
			ABORTED_CONNECTS: '2',
			BINLOG_CACHE_DISK_USE: '0',
			BINLOG_CACHE_USE: '0',
			BINLOG_STMT_CACHE_DISK_USE: '0',
			BINLOG_STMT_CACHE_USE: '0',
			BYTES_RECEIVED: '654871',
			BYTES_SENT: '212454927',
			COM_ADMIN_COMMANDS: '594',
			...
		}
	*/
});

connection.users(function(err, users) {
    console.dir({users:users});
    /* Example:
		users: [
			{
				Host: 'localhost',
				User: 'root',
				Password: '*90E462C37378CED12064BB3388827D2BA3A9B689',
				Select_priv: 'Y',
				Insert_priv: 'Y',
				Update_priv: 'Y',
				Delete_priv: 'Y',
				Create_priv: 'Y',
				Drop_priv: 'Y',
				Reload_priv: 'Y',
				Shutdown_priv: 'Y',
				Process_priv: 'Y',
				File_priv: 'Y',
				Grant_priv: 'Y',
				References_priv: 'Y',
				Index_priv: 'Y',
				Alter_priv: 'Y',
				Show_db_priv: 'Y',
				Super_priv: 'Y',
				Create_tmp_table_priv: 'Y',
				Lock_tables_priv: 'Y',
				Execute_priv: 'Y',
				Repl_slave_priv: 'Y',
				Repl_client_priv: 'Y',
				Create_view_priv: 'Y',
				Show_view_priv: 'Y',
				Create_routine_priv: 'Y',
				Alter_routine_priv: 'Y',
				Create_user_priv: 'Y',
				Event_priv: 'Y',
				Trigger_priv: 'Y',
				Create_tablespace_priv: 'Y',
				ssl_type: '',
				ssl_cipher: <Buffer >,
				x509_issuer: <Buffer >,
				x509_subject: <Buffer >,
				max_questions: 0,
				max_updates: 0,
				max_connections: 0,
				max_user_connections: 0,
				plugin: '',
				authentication_string: ''
			}, ...
		]
	*/
});
```