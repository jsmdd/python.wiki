## 什么是单元测试？
单元测试（unit testing），是指对软件中的最小可测试单元进行检查和验证。对于单元测试中单元的含义，一般来说，要根据实际情况去判定其具体含义，如C语言中单元指一个函数，Java里单元指一个类，图形化的软件中可以指一个窗口或一个菜单等。总的来说，单元就是人为规定的最小的被测功能模块。单元测试是在软件开发过程中要进行的最低级别的测试活动，软件的独立单元将在与程序的其他部分相隔离的情况下进行测试。

## 单元测试是谁做的？
单元测试与其他测试不同，单元测试可看作是编码工作的一部分，应该由程序员完成，也就是说，经过了单元测试的代码才是已完成的代码，提交产品代码时也要同时提交测试代码。测试部门可以作一定程度的审核。

## Python怎么做单元测试？
python使用unittest模块进行单元测试开发。

官方文档：https://docs.python.org/zh-cn/3/library/unittest.html

## 一个简单的例子
> test.py
```python
import unittest
import sys
 
# 单元测试类都需要继承 unittest.TestCase
class TestStringMethods(unittest.TestCase):
 
    @classmethod
    def setUpClass(cls):
        '''
        测试类执行的过程中，只会执行一次，可以用来初始化资源，多个函数共用的资源
        '''
        print('run setUpClass')
 
    @classmethod
    def tearDownClass(cls):
        '''
        测试类执行的过程中，只会执行一次，可以用来释放资源
        '''
        print('run tearDownClass')
 
    def setUp(self):
        '''
        【每个】测试函数被调用之前都会调用setUp函数，可以在这个函数内做一些环境准备或者初始化工作。
        '''
        # 这里可以执行初始化等操作
        pass
 
    def tearDown(self):
        '''
        【每个】测试函数结束后都会调用tearDown函数，可以在这个函数内做一些释放资源之类的工作。
        '''
        # 这里可以执行释放资源等操作
        pass
 
    def test_upper(self):
        # 断言：是否相等
        self.assertEqual('foo'.upper(), 'FOO')
 
    def test_isupper(self):
        # 断言：是否为 True 或者 False
        self.assertTrue('FOO'.isupper())
        self.assertFalse('Foo'.isupper())
 
    def test_split(self):
        s = 'hello world'
        self.assertEqual(s.split(), ['hello', 'world'])
        # 断言：是否会抛出指定异常
        with self.assertRaises(TypeError):
            s.split(2)
 
    # 跳过指定的测试用例
    @unittest.skip("demonstrating skipping")
    def test_nothing(self):
        self.fail("shouldn't happen")
 
    # 根据条件跳过指定的测试用例
    @unittest.skipIf(3>1,
                     "not supported in this library version")
    def test_skipif(self):
        print('只有不符合条件才会运行这个测试用例')
 
    # 只有符合条件才跳过
    @unittest.skipUnless(sys.platform.startswith("win"), "requires Windows")
    def test_windows_support(self):
        # windows specific testing code
        print('只支持windows')
 
    def test_maybe_skipped(self):
        if True:
            self.skipTest("external resource not available")
        # 上面检查通过才会执行测试案例
        print('test_maybe_skipped')
 
    # 把测试标记为预计失败。如果测试不通过，会被认为测试成功；如果测试通过了，则被认为是测试失败。
    @unittest.expectedFailure
    def test_must_fail(self):
        raise TypeError
        #print('run test_must_fail')
 
    # 子测试
    def test_even(self):
        '''
        如果多个测试的差异非常小，可以使用 subTest
         
        使用subTest的好处：如果在这个案例内不使用subTest，出现异常后就会测试会直接停止，无法知道是循环到哪一步出现了问题，
        使用subTest后，测试失败会打印i值的信息，如：FAIL: test_even (__main__.NumbersTest) (i=3)
        '''
        for i in range(0, 6):
            with self.subTest(i=i):
                self.assertEqual(i % 2, 0)
 
 
# 跳过指定的测试类
@unittest.skip("showing class skipping")
class MySkippedTestCase(unittest.TestCase):
    def test_not_run(self):
        pass
 
if __name__ == '__main__':
    unittest.main()
```

## 执行单元测试
python test.py  # test.py里需要有 unittest.main()，如上面例子

python -m unittest test_module1 test_module2 # 执行指定模块内的单元测试

python -m unittest test_module.TestClass # 执行指定类的单元测试

python -m unittest test_module.TestClass.test_method # 执行指定测试函数

python -m unittest # 搜索当前目录下的单元测试代码进行测试，若需要使用探索性测试，所有的测试文件必须是modules或packages。探索性测试

## Mock的简单实用
官方文档：https://docs.python.org/zh-cn/3/library/unittest.mock.html

如果单元测试的函数涉及外部请求，如请求数据库、外部接口等，你就可能会需要使用Mock来模拟一些函数的实现。单元测试应该只针对当前单元进行测试, 所有的内部或外部的依赖应该是稳定的, 已经在别处进行测试过的.使用mock 就可以对外部依赖组件实现进行模拟并且替换掉, 从而使得单元测试将焦点只放在当前的单元功能。
```python
from unittest.mock import MagicMock
from unittest import TestCase
import unittest
 
class ProductClass(object):
 
    def getPriceFromDb(self):
        print('call ProductClass.getPriceFromDb')
        # 假设这里需要访问数据库获取产品价格
        # ...
        return 100
 
    def highValue(self):
        prices = self.getPriceFromDb()
 
        return prices > 50
 
    def getExternalPrice(self):
        print('call ProductClass.getExternalPrice')
        # 假设这里需要爬取外网价格
        # ...
        return 120
 
    def priceAdvantage(self):
        price = self.getPriceFromDb()
        externalPrice = self.getExternalPrice()
 
        print('price: %s' % price)
        print('externalPrice: %s' % externalPrice)
        return price < externalPrice
 
 
def mockGetExtPrice():
    return 50
 
 
class TestProduct(TestCase):
 
    def testHighValue(self):
        product = ProductClass()
        # 将对象的方法替换成返回固定函数的Mock对象
        product.getPriceFromDb = MagicMock(return_value=30)
        self.assertFalse(product.highValue())
 
    def testExternalPrice(self):
        product = ProductClass()
        # 将对象方法替换成另外的一个函数 mockGetExtPrice
        product.getExternalPrice = MagicMock(side_effect=mockGetExtPrice)
        self.assertFalse(product.priceAdvantage())
 
 
 
 
if __name__ == '__main__':
 
    unittest.main()
```