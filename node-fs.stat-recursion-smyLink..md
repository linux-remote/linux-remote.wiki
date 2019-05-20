```js
var fs = require('fs');


console.log('lstat abc', fs.lstatSync('./abc').ino);
console.log('lstat abc.link', fs.lstatSync('./abc.link').ino);
console.log('lstat abc.link.link', fs.lstatSync('./abc.link.link').ino);
console.log('stat abc', fs.statSync('./abc').ino);
console.log('stat abc.link', fs.statSync('./abc.link').ino);
console.log('stat abc.link.link', fs.statSync('./abc.link.link').ino);

/* result:
lstat abc 196921
lstat abc.link 196919
lstat abc.link.link 196948
stat abc 196921
stat abc.link 196921
stat abc.link.link 196921
*/

```