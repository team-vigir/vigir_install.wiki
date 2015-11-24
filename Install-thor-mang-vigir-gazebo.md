The following assumes you followed the common install instructions [[here|Home]]. This installation installs onboard software, OCS (Operator Control Station) and Thor-Mang specific robot model and gazebo simulation packages.

* Run the install script:
```
roscd
../rosinstall/install_scripts/install_thor_mang_all.sh
```
Note there might be a reported issue due to Gazebo2 package not being installable. You can safely ignore this.
* Build
```
vigir make
```


If you want to use the FlexBE Chrome app, you also have to follow [these instructions](https://github.com/team-vigir/flexbe_behavior_engine/wiki/Chrome-App-Setup).