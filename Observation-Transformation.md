### Magnitude Baseline Shifter

[Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/Magnitude%20Baseline%20Shifter%20Plug-In.pdf)

Description: Allows the magnitude baseline of a set of observations to be shifted up or down by a specified amount. This action can be undone and re-applied via the `Edit` menu.

Author: David Benn

### VeLa Observation Transformer
<!--
[Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/Magnitude%20Baseline%20Shifter%20Plug-In.pdf)
-->
Description: Allows the magnitude and error of a set of observations to be modified via a VeLa function with this signature: `do(mag:ℝ err:ℝ):list`, where the list contains the modified magnitude and error. This action can be undone and re-applied via the `Edit` menu. Here is an example of a `do` function (slightly contrived: multiplying the magnitude by 10):
~~~
do(mag:ℝ err:ℝ):list {
  [ mag*10 err]
}
~~~
The transformer is accessed via the VeLa Observation Transformer item in the Tools menu:

<img width="600" alt="VeLaObsTransformer" src="https://github.com/user-attachments/assets/16697014-d9e4-481b-92d2-8d51e9683733" />

The `Run` button can be used to test the function, e.g. by first entering `do(5.3 2)` after the function. The OK button applies the function to the series selected before the dialog box above opens.

Author: David Benn
<!--
### Magnitude and Time Shifter

[Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/Magnitude%20and%20Time%20Shifter%20Plug-In.pdf)

Description: Allows the time and/or magnitude of a set of observations to be shifted by a specified amount. This action can be undone and re-applied via the `Edit` menu.

Author: David Benn
-->