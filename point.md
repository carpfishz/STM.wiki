전통시장 활성화를 위하여 포인트 제도를 도입하고자 한다.

물건을 구매할 때 애플리케이션에 내장되어 있는 바코드를 사용해 적립, 사용할 수 있다.<br />
바코드는 애플리케이션을 처음 설치할 때 생성된다.

바코드는 [zxing library][link1]를 사용하기로 했다.
[link1]: https://github.com/zxing/zxing
바코드는 고유한 값을 가져야 하는데, 우리는 안드로이드 고유 기기 번호를 사용하여 생성하기로 했다.<br />
[anroid 고유 기기 번호 얻는법][link2]
[link2]: http://blog.daum.net/creazier/15310297

바코드 생성 결과<br />
![barcode sample](barcode_first.jpg)

안드로이드 고유번호<br />
![unique_value](AndroidId.jpg)

회전 모습<br />
![rotation](barcode_rotation.jpg)

last edit: Sangmin Lee