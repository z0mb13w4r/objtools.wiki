## VERSION

```bash
convert-ng -V
```
![convert-ng version](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-version.png)

## BASE

```bash
echo MJQXGZJTGIQGS4ZAON2XAZLSEBRW63LNN5XCA2LOEBBVIRRHOM====== | convert-ng base32d -
```
![convert-ng base32d](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-base32d.png)

```bash
echo "2W1V8GQ5TELfYurYCZvEQV1q6RhagcEwZgi7n25vVvS" | convert-ng base58d -
```
![convert-ng base58d](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-base58d.png)

```bash
echo RWFjaCBCYXNlNjQgZGlnaXQgcmVwcmVzZW50cyBleGFjdGx5IDYgYml0cyBvZiBkYXRhLg== | convert-ng base64d -
```
![convert-ng base64d](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-base64d.png)

```bash
echo "<+oue+DGm>@UX=h3&N;" | convert-ng base85d -
```
![convert-ng base85d](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-base85d.png)

```bash
echo "base32 is super common in CTF's" | convert-ng base32e -
```
![convert-ng base32e](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-base32e.png)

```bash
echo "base58 is super common in CTF's" | convert-ng base58e -
```
![convert-ng base58e](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-base58e.png)

```bash
echo "Each Base64 digit represents exactly 6 bits of data." | convert-ng base64e -
```
![convert-ng base64e](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-base64e.png)

## BIN

```bash
echo "lets try some binary out!" | convert-ng bin8e -
```
![convert-ng bin8e](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-bin8e.png)

```bash
echo "lets try some binary out!" | convert-ng bin16e -
```
![convert-ng bin16e](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-bin16e.png)

```bash
echo "lets try some binary out!" | convert-ng bin32e -
```
![convert-ng bin32e](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-bin32e.png)

## ROT

```bash
echo "Ebgngr zr 13 cynprf!" | convert-ng rot13 -
```
![convert-ng rot13](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-rot13.png)

```bash
echo "*@F DA:? >6 C:89E C@F?5 323J C:89E C@F?5 Wcf E:>6DX" | convert-ng rot47 -
```
![convert-ng rot47](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-rot47.png)

## VIGENERE

```bash
echo "B lhb jbgrtske podaee" | convert-ng vigenered{'tango'} -
```
![convert-ng vigenered](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-vigenered.png)

```bash
echo "I luv vigenere cipher" | convert-ng vigeneree{'tango'} -
```
![convert-ng vigeneree](https://github.com/z0mb13w4r/z0mb13w4r/blob/main/convert-ng/convert-ng-vigeneree.png)
