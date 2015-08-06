A page created to analyse issues using the Wiki with a real-live toolkit example from Laurent
Issues I have to figure out,  
1. how to carry out numbered instructions across a code sample, note how numbering starts at 1 after each code sample  
2. how to best handle images/screenshots, I suspect we would have to load up into GitHub repository   
3. also need to get syntax highlighting for our code extensions  
4. the wiki page area is one flat directory.  If we needed any structure it would have to be via naming convention  


### Table of Contents
* [Quick Summary](#quick-summary)
* [Environment](#environment)
* [Step by Step process](#step-by-step-process)

# Quick Summary
On Android™ devices running GMA apps, the Genero language can be extended with the Java interface.

The GMA executes a program in a JVM process and therefore does not require more resources to execute Java code.

We distinguish the following use cases where the Java interface of Genero can be used in GMA:
* Use classes from the [standard Java or Android Java library](http://www.generomobile.com/online_documentation/fjs-fgl-manual/c_fgl_JavaBridge_gma_java.html).
* Implement and use [user-defined Java classes](http://www.generomobile.com/online_documentation/fjs-fgl-manual/c_fgl_JavaBridge_gma_user_ext.html), requiring GMA packaging.
* Implement and execute a [user-defined Android activity](http://www.generomobile.com/online_documentation/fjs-fgl-manual/c_fgl_JavaBridge_gma_activity.html), requiring GMA packaging.

Java may also be used to extend the GMA front-end with user-defined front-calls. For details, see [Implement front-call modules for GMA](http://www.generomobile.com/online_documentation/fjs-fgl-manual/c_fgl_frontcalls_user_ext_gma.html).

This howto is a complement to the documentation on howto implement GMA extensions for activity and front-call, both requiring to built custom GMA packages.

The sample used can be downloaded [here](https://intranet.4js.com/fourjs/files/index.php?page=viewfile&filepath=/users/USA/lg/public/samples/gma-extension-packaging.zip).

# Environment
* GMA CCR 1.10.08 or newer
* Tested with Android Studio 1.1.0
* API Android Tools 22

# Step by Step process
1. unzip gma-extension-packaging.zip (let's call it <root> directory)  
  <root>/extension-4gl: GM project with 4gl files  
  <root>/extension-packages: will have new scaffolding and new .apk  
  <root>/extension-project: will contains Android studio project that builds new scaffolding  
  <root>/extension-scaffolding: will contain new scaffolding that builds the new .apk  
  <root>/extension-sources: contains java class and AndroidManifest.xml for the test:  

  MyCustomActivity.java for the Activity

```java
package mygma.extension;
 
import android.app.Activity;
import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.TextView;
 
public class MyCustomActivity extends Activity {
 
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
            Button button = new Button(this);
            button.setText("Quit");
                setContentView(button);
            button.setOnClickListener(
                new View.OnClickListener() {
                public void onClick(View v) {
                    int resultCode = 0;
                    Intent resultData = new Intent();
                        resultData.putExtra("MyKey", "MyValue");
                        setResult(resultCode, resultData);
                        finish();
                    }
                });
    }
}
```
  MyJavaFrontcall for the front-call: note that since a frontcall doesn’t require a popup, AndroidManifest.xml doesn’t need to be updated
```java
package mygma.extension;
 
import android.content.Intent;
import android.os.Bundle;
 
import com.fourjs.gma.extension.v1.IFunctionCall;
import com.fourjs.gma.extension.v1.IFunctionCallController;
 
public class MyCustomFrontcall implements IFunctionCall {
 
    private IFunctionCallController mController;
 
    @Override
    public void setFunctionCallController(IFunctionCallController controller) {
        mController = controller;
    }
 
    @Override
    public void invoke(Object[] args) throws IllegalArgumentException {
        if (args.length != 1) {
        throw new IllegalArgumentException("HelloWorld takes one argument");
    ; }
 
    mController.returnValues(this, "Hello " + args[0].toString());
    }
 
    @Override
    public void onSaveInstanceState(Bundle state) {
    }
 
    @Override
    public void onRestoreInstanceState(Bundle state) {
    }
 
    @Override
    public void onActivityResult(int returnCode, Intent data) {
    }
}
```
2. from <GMDIR>/gma, unzip fjs-gma-*-android-extension-project.zip in directory <root>/extension-project/gma-extension-project
3. copy/merge directory <root>/extension-sources/extension in directory <root>/extension-project/gma-extension-project
  Make sure AndroidManifest.xml in the destination has been replaced and references ‘MyCustomActivity’:  
```xml
  <manifest xmlns:android="http://schemas.android.com/apk/res/android" package="mygma.extension">  
      <application>  
          <activity android:name=".MyCustomActivity"/>  
      </application>  
  </manifest>  
```
4. in Android Studio (might take a while), open an existing android project: directory <root>/extension-project/gma-extension-project
5. in the Project vertical panel  
  * open testapp->java->gmaextension.gmaextension->TestActivity  
  * add "import mygma.extension.MyCustomActivity;"  
  * add "import mygma.extension.MyCustomFrontcall;”    
  ![](https://intranet.4js.com/fourjs/uploads/modules/wiki/2015-07-08_0929.png)  
  * uncomment the code for startActivity  
  * uncomment code to Instantiate your custom function frontcall  
  * Replace with 'MyFunctionCall' with 'MyCustomFrontcall'    
  ![](https://intranet.4js.com/fourjs/uploads/modules/wiki/2015-07-08_0933.png)  
  test that your app is working in Android (green arrow / run testapp). If an Android emulator is not already started, choose to start a new one
  In overflow action, choose "Run Activity". It shows a "Quit" button. Click on "Quit" closes the activity.  
  ![](https://intranet.4js.com/fourjs/uploads/modules/wiki/2015-07-08_0943.png)  
  Problem encountered during this step:
  * Execution failed for task ':testapp:packageDebug'.> Failed to read key from keystore => Solution was to delete ~/.android/debug.keytore, restart Android Studio and let it recreate a new one
  * FourJs java libraries not found => Build Menu, Clean project
6. build the extension in release mode
  * in vertical bottom tab "Build Variants", change "extension" and "testapp" from "debug" to "release" mode
  * in menu select Build->"Make Project"  
  ![](https://intranet.4js.com/fourjs/uploads/modules/wiki/2015-07-08_0946.png)  
7. in directory <root>/extension-project/gma-extension-project/extension/build/outputs/scaffolding
  * copy new fjs-gma-.*-scaffolding.zip in <root>/extension-packages directory
  * unzip this new fjs-gma-.*-scaffolding.zip in <root>/extension-scaffolding directory
8. in directory <root>/extension-scaffolding, from a Studio / Tools / Genero Tools / Genero Workplace console do command:
  * gradlew build
  * copy the new fj-gma-* apk from <root>/extension-scaffolding/app/build/outputs/apk to <root>/extension-packages. This directory now contains 2 apk's and one scaffolding zip file
9. use GM application in <root>/extension-4gl to test the extension
  * in GM configuration, change GMADIR environment variable to <root>/extension-packages
  * build, deploy and test your application, you should see the same result as for the testapp java sample

