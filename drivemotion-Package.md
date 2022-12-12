Although this was the first attempt at moving a 7 DOF arm in a swing motion that led to the `trackgui` package, think of this more as a subset of the functionality that `trackgui` can do.

## `Trajectory` Class

See the [`trackgui Package`](https://github.com/harnett1/me133a/wiki/trackgui-package#trajectory-class) section. The only difference is that `drivemotion` didn't use a weighted Jacobian inverse--just the pseudoinverse.

## `GazeboNodeInterface` Class

See the [`trackgui Package`](https://github.com/harnett1/me133a/wiki/trackgui-package#gazebointerfacenode-class) section. The difference is that there is no ball tracking--and, thus, no flags indicating different functionalities in `Trajectory.evaluate()`--that influences joint state control.
