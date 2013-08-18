Methods: where, select, update, insert, upsert, delete

```js
var where = connection.where({
	id: 5,
	year: ">2010",
	price: "100..200",
	level: "<=3",
	sn: "*str?",
	label: "str",
	code: "(1,2,4,10,11)"
});
console.dir(where);
// Output: "id = 5 AND year > '2010' AND (price BETWEEN '100' AND '200') AND 
// level <= '3' AND sn LIKE '%str_' AND label = 'str' AND code IN (1,2,4,10,11)"

connection.select('Language', '*', { LanguageId: "1..3" }, function(err, results) {
	console.dir({select:results});
});

connection.insert('Language', {
	LanguageName: 'Tatar',
	LanguageSign:'TT',
	LanguageISO:'TT',
	Caption:'Tatar'
}, function(err, recordId, query) {
	console.dir({insert:recordId});
});

connection.update('Language', {
	LanguageId: 25,
	LanguageName:'Tatarca',
	LanguageSign:'TT',
	LanguageISO:'TT',
	Caption:'Tatarca'
}, function(err, affectedRows, query) {
	console.dir({update:affectedRows});
});

connection.upsert('Language', {
	LanguageId: 25,
	LanguageName:'Tatarca',
	LanguageSign:'TT',
	LanguageISO:'TT',
	Caption:'Tatarca'
}, function(err, affectedRows, query) {
	console.dir({upsert:affectedRows});
});

connection.delete('Language', { LanguageSign:'TT' }, function(err, affectedRows, query) {
	console.dir({delete:affectedRows});
});
```