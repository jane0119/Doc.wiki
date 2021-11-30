AndroidTV出口海外市场需要google test认证，Google为AndroidTV开发商准备了一系列的测试套件，用于提高app/framework/hal的相容性，进一步提升开发者/用户体验。对于开发者来说就是需要测试-解决-测试相关module fail项，除了google waive项之外，其余的fail issue全都要解决：不管用什么的方式（不能修改原始套件）。

CTS：Compatibility Test Suite，用于测试App和framework的兼容性。

VTS：Vendor Test Suite，向上用于测试与framework相容，向下测试与OS kernel的相容性。 

GTS：Google Mobile Service Test suite，测试google GMS相关服务的套件。

STS：Security Test Suite，主要用于测试Android Security Pacth是否有生效。

CTS Verifier：CTS的补充，需要手动验证。（相机、传感器、蓝牙等）


————————————————
版权声明：本文为CSDN博主「fchyang」的原创文章，遵循CC 4.0 BY-SA版权协议，转载请附上原文出处链接及本声明。
原文链接：https://blog.csdn.net/fchyang/article/details/92666631

CTS env setup:https://source.android.com/compatibility/cts/setup
CTS test case suite:https://source.android.com/compatibility/cts/downloads