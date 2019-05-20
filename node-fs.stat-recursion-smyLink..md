```js
var fs = require('fs');
const stat = fs.lstatSync('./abc.link');
const stat2 = fs.lstatSync('./abc.link.link');

console.log('lstat abc', fs.lstatSync('./abc').ino);
console.log('lstat abc.link', stat.ino);
console.log('lstat abc.link.link', stat2.ino);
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