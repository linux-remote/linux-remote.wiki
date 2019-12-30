## --
### mv,cp,ln 等 名字前有 `-` 会出错。双引号、单引号包裹也不行。
```
mv "/home/dw/fs2/sss.js-SymLink" "-Ya49vRe-skZWvxszWFUIazMCzNQBIUV"
mv: invalid option -- 'Y'
Try 'mv --help' for more information.

ln -s "/home/dw/fs/GCN-taiwan.png" "-OZt4DHvg2Zn6OKlzrOlY9fFft-s9cWU".lnk
ln: invalid option -- 'O'
Try 'ln --help' for more information.

mkdir '-ccc'
mkdir: invalid option -- 'O'
Try 'mkdir --help' for more information.
```
### 解决方法
加上 `--`
```
mkdir -- '-ccc'
// no problem
```
引用： https://www.linuxquestions.org/questions/linux-software-2/problem-with-mv-and-cp-771043/
## Username can be not same.