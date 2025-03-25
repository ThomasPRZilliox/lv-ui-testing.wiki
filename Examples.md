# PyTest Examples

<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Example 1 - Plot](#example-1-plot)
- [Example 2 - Value](#example-2-value)
- [Example 3 - Subpanel](#example-3-subpanel)
- [Example 4 - String](#example-4-string)

<!-- TOC end -->

<!-- TOC --><a name="example-1-plot"></a>
## Example 1 - Plot

In that first example the [Python script](https://github.com/ThomasPRZilliox/lv-ui-testing/blob/main/src/python/example/example1.py) (using the pytest framework) will do the following:
1. Check that the front most VI is "example 1 - plot.vi"
2. Click on the button "Generate new plots"
3. Store the new value of the graph
4. Click again on the button "Generate new plots"
5. Store the new value of the graph
6. Compare the two values, the test is passed if they differ.

![example 1 - plot](https://raw.githubusercontent.com/ThomasPRZilliox/lv-ui-testing/main/doc/example1.gif)

<!-- TOC --><a name="example-2-value"></a>
## Example 2 - Value

In that second example the [Python script](https://github.com/ThomasPRZilliox/lv-ui-testing/blob/main/src/python/example/example2.py) (using the pytest framework) will do the following:
1. Check that the front most VI is "example 2 - value.vi"
2. Using the parametrized function of pytest, set a value to control labelled "myNumber"
3. Then get the value of the control labelled "myNumber" and the boolean indicator "greater"
4. If the boolean indicator "greater" si TRUE when "myNumber" is > 5,  then the test is passed


![example 2 - value](https://raw.githubusercontent.com/ThomasPRZilliox/lv-ui-testing/main/doc/example2.gif)

<!-- TOC --><a name="example-3-subpanel"></a>
## Example 3 - Subpanel

In that third example the [Python script](https://github.com/ThomasPRZilliox/lv-ui-testing/blob/main/src/python/example/example3.py) (using the pytest framework) will do the following:
1. Check that the front most VI is "example 3 - subpanel.vi"
2. Click on the Sub Panel 1 control
3. Check that the supbanel is displaying the appropriate VI (which is similar to example 1)
4. Repeate the test of example 1
5. Click on the Sub Panel 2 control
6. Check that the supbanel is displaying the appropriate VI (which is similar to example 2)
7. Repeate the test of example 2

![example 3 - Subpanel](https://raw.githubusercontent.com/ThomasPRZilliox/lv-ui-testing/main/doc/example3.gif)

<!-- TOC --><a name="example-4-string"></a>
## Example 3 - Subpanel

In that fourth example the [Python script](https://github.com/ThomasPRZilliox/lv-ui-testing/blob/main/src/python/example/example4.py) (using the pytest framework) will do the following:
1. Check that the front most VI is "example 4 - string.vi"
2. Update the control "String" in the following way (Set it to "Hello", read it and add to its current value " World")
3. Check that the string control now display "Hello World"
4. Check that the tree control is unselected.
5. Select the parent item of the tree and check that it is indeed selected
6. Select the items "Child 1" and "Child 2" then ensure they are both selected

![example 4 - String](https://raw.githubusercontent.com/ThomasPRZilliox/lv-ui-testing/main/doc/example4.gif)

