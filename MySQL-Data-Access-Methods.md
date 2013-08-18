Methods: queryRow, queryValue, queryArray, queryHash, queryKeyValue, count.

```js
var query = connection.queryRow('SELECT * FROM Language where LanguageId=?', [3], function(err, row) {
	console.dir({queryRow:row});
	/* Example:
		row: {
			LanguageId: 3,
			LanguageName: 'Russian',
			LanguageSign: 'ru',
			LanguageISO: 'ru',
			Caption: 'Русский'
		}
	*/
});

var query = connection.queryValue('SELECT LanguageName FROM Language where LanguageId=?', [8],
	function(err, name) {
	console.dir({queryValue:name});
	/* Example:
		name: 'Italiano'
	*/
});

var query = connection.queryArray('SELECT LanguageSign FROM Language', [], function(err, result) {
	console.dir({queryHash:result});
	/* Example:
		queryArray: [ 'de', 'en', 'es', 'fr', 'it', 'pl', 'ru', 'ua' ]
	*/
});

var query = connection.queryHash(
	'SELECT LanguageSign, LanguageId, LanguageName, Caption, LanguageISO FROM Language', [],
function(err, result) {
	console.dir({queryHash:result});
	/* Example:
		queryHash: {
			en: {
				LanguageSign: 'en',
				LanguageId: 2,
				LanguageName: 'English',
				Caption: 'Английский',
				LanguageISO: 'en' },
			ru: {
				LanguageSign: 'ru',
				LanguageId: 3,
				LanguageName: 'Russian',
				Caption: 'Русский',
				LanguageISO: 'ru' },
			de: {
				LanguageSign: 'de',
				LanguageId: 7,
				LanguageName: 'Deutsch',
				Caption: 'Немецкий',
				LanguageISO: 'de' },
			it: {
				LanguageSign: 'it',
				LanguageId: 8,
				LanguageName: 'Italiano',
				Caption: 'Итальянский',
				LanguageISO: 'it'
			}
		}
	*/
});

var query = connection.queryKeyValue(
	'SELECT LanguageISO, LanguageName FROM Language', [], function(err, keyValue) {
	console.dir({queryKeyValue:keyValue});
	/* Example:
		keyValue: {
			en: 'English',
			ru: 'Russian',
			uk: 'Ukrainian',
			es: 'Espanol',
			fr: 'Francais',
			de: 'Deutsch',
			it: 'Italiano',
			pl: 'Poliski'
		}
	*/
});

var query = connection.count('Language', { LanguageId: ">3" }, function(err, count) {
	console.dir({count:count});
	/* Example:
		count: 9
	*/
});
```