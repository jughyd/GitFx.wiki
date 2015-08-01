# Setting up GitFx with IntelliJ Idea 

***

1. Clone GitFx repository 
You can do this with git command line or use GitFx clone(if you have an older build already running) ![Git Clone with GitFx](http://s28.postimg.org/5qo4yoep9/Screen_Shot_2015_08_01_at_10_23_31_pm.png)

2.  Click on File -> Open. Point IntelliJ to the location where you cloned GitFx. IntelliJ will scan your pom.xml and import your project. Your Project should like this.

 ![Intellij Project](http://s23.postimg.org/4mo4er40b/Screen_Shot_2015_08_01_at_10_27_01_pm.png)

3. Right Click on GitFx and click on Make Module GitFx

4. Navigate to the GitFxApp file in the Project Window. Right Click on the File and select GitFxApp.main().
![Running GitFxApp](http://s17.postimg.org/p0t87kk7j/Screen_Shot_2015_08_01_at_10_36_25_pm.png)

5. To Run the Tests Right Click on GitFx (root) and select Run 'All Tests' in the context menu. All tests must pass. If they don't, raise a issue against the repository. GitFx is built regularly with travis-ci on every pull request. So chances of tests failing is low :+1: But if they do please raise a issue and optionally fix it 