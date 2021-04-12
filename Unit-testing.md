# ## **Overview**

PyTest is a testing framework that allows users to write test codes using Python programming language. It helps you to write simple and scalable test cases for databases, APIs, or UI. PyTest is mainly used for writing tests for APIs. It helps to write tests from simple unit tests to complex functional tests. 
While pytest is not the default in python related workstations like pycharm, we can easily add it with the command 'pip install pytest'

## **Pytest fixture**
Fixtures are used when we want to run some code before every test method. So instead of repeating the same code in every test we define fixtures. Usually, fixtures are used to initialize database connections, pass the base , etc 

 
Test class
A test method can use a Pytest fixture by mentioning the fixture as an input parameter. For example a test case would like this:

    import pytest
    @pytest.fixture
      def supply_AA_BB_CC():
   	  aa=25
 	  bb =35
	  cc=45
	  return [aa,bb,cc]

      def test_comparewithAA(supply_AA_BB_CC):
	  zz=35
	  assert supply_AA_BB_CC[0]==zz,"aa and zz comparison failed"

      def test_comparewithBB(supply_AA_BB_CC):
	  zz=35
	  assert supply_AA_BB_CC[1]==zz,"bb and zz comparison failed"

      def test_comparewithCC(supply_AA_BB_CC):
	  zz=35
	  assert supply_AA_BB_CC[2]==zz,"cc and zz comparison failed"

## **Test suite**

A test suite is a collection of test classes, test suites, or both. It is used to aggregate tests that should be executed together.

# **Test runner**

A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.

# **Assertions in Pytest**

Pytest assertions are checks that return either True or False status. In Python Pytest, if an assertion fails in a test method, then that method execution is stopped there. The remaining code in that test method is not executed, and Pytest assertions will continue with the next test method.

Basic Example

assert "hello" == "Hai" is an assertion failure.
assert 4==4 is a successful assertion
assert True is a successful assertion
assert False is an assertion failure.


## **Run tests by markers**

Pytest allows us to set various attributes for the test methods using pytest markers, @pytest.mark . To use markers in the test file, we need to import pytest on the test files.

Here we will apply different marker names to test methods and run specific tests based on marker names. We can define the markers on each test names by using @pytest.mark.<name>. For example:
     
     import pytest
     @pytest.mark.set1
     def test_file1_method1():
	   x=5
	   y=6
	   assert x+1 == y,"test failed"
	   assert x == y,"test failed because x=" + str(x) + " y=" + str(y)

     @pytest.mark.set2
     def test_file1_method2():
	   x=5
	   y=6
	   assert x+1 == y,"test failed"



### **Usage**

    Import pytest
    Test class if identified with names starting with test_ or ending with _test 
    From terminal run command: py.test <filename>

## **Testing these methods:**

    def add(x, y):
       return x + y


    def subtract(x, y):
       return x - y


    def multiply(x, y):
       return x * y


    def divide(x, y):
       if y == 0:
          raise ValueError('Can not divide by zero!')
       return x / y

### **Test Class**


    import pytest

    def test_file1_method1():
	    x=9
	    y=3
	    assert x+y == 12,"test passes"
	    assert x == y,"test failed"
    def test_file1_method2():
	    x=9
	    y=3
	    assert x*y == 27, "test passed" 
    def test_file1_method3():
	    x=9
	    y=3
	    assert x-y == 6, "test passed"
    def test_file1_method2():
	    x=9
	    y=3
	    assert x/y == 3, "test passed"

