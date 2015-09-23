The Synapse Framework allows you to easily integrate and track iBeacon usage in your iOS and Android apps.

In order to successfully communicate with the back-end and start monitoring your beacons you will need to follow a few easy steps, you can use our sample App as a reference:

<a href="https://github.com/synapseTek/Synapse-Sample-Android" target="_blank">Check out our Sample App on GitHub</a>
<h2 id="add">Add the SDK to your Android Studio Project</h2>
The SDK is distributed as two .aar packages, please copy those packages in the libs folder of your app module (if the directory doesn't exists create it).

Open the main <strong>build.gradle</strong> of your Application (Module:app) add:
<pre><code>repositories {
<span class="indent-1">mavenCentral()</span>
<span class="indent-1">flatDir {</span>
<span class="indent-2">dirs 'libs'</span>
<span class="indent-1">}</span>
}</code></pre>
Inside the "android" object add:
<pre><code>packagingOptions {
<span class="indent-1">exclude 'META-INF/DEPENDENCIES.txt'</span>
<span class="indent-1">exclude 'META-INF/LICENSE.txt'</span>
<span class="indent-1">exclude 'META-INF/NOTICE.txt'</span>
<span class="indent-1">exclude 'META-INF/NOTICE'</span>
<span class="indent-1">exclude 'META-INF/LICENSE'</span>
<span class="indent-1">exclude 'META-INF/DEPENDENCIES'</span>
<span class="indent-1">exclude 'META-INF/notice.txt'</span>
<span class="indent-1">exclude 'META-INF/license.txt'</span>
<span class="indent-1">exclude 'META-INF/dependencies.txt'</span>
<span class="indent-1">exclude 'META-INF/LGPL2.1'</span>
}</code></pre>
inside the "dependencies" object add:
<pre><code>compile(name:'mindtek-synapse', ext:'aar')
compile(name:'mindtek-common', ext:'aar')</code></pre>
<h2 id="configure">Configure AndroidManifest.xml</h2>
Open the main AndroidManifest.xml, add this code in the main object for configuring the permissions needed by the framework:
<pre><code>&lt;uses-permission android:name="android.permission.INTERNET" /&gt;
<span class="indent-1">&lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /&gt;</span>
<span class="indent-1">&lt;uses-permission android:name="android.permission.GET_ACCOUNTS" /&gt;</span>
<span class="indent-1">&lt;uses-permission android:name="android.permission.WAKE_LOCK" /&gt;</span>
<span class="indent-1">&lt;uses-permission android:name="android.permission.BLUETOOTH" /&gt;</span>
<span class="indent-1">&lt;uses-permission android:name="android.permission.BLUETOOTH_ADMIN" /&gt;</span>
<span class="indent-1">&lt;uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /&gt;</span>
<span class="indent-1">&lt;uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" /&gt;</span>
<span class="indent-1">&lt;uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" /&gt;</span>
<span class="indent-1">&lt;uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" /&gt;</span>
<span class="indent-1">&lt;uses-feature</span>
<span class="indent-2">android:name="android.hardware.bluetooth_le"</span>
<span class="indent-2">android:required="false" /&gt;</span></code></pre>
<h2 id="dependencies">Add dependencies</h2>
Our framework rely on two external libraries that need to be added to your application, the <strong>Google Play Services library</strong> and <strong>AltBeacon beacon library</strong>.

In Android Studio, right click on the app module, select "Open Module Settings".

In the dependencies tab, click on the + button and select <strong>library dependencies</strong>.

<img class="alignnone wp-image-184 size-full" src="http://www.synapsemanager.io//wp-content/uploads/2015/04/add_dependencies.png" alt="add_dependencies" width="1048" height="841" />

Find and add the <strong>Google Play Services library</strong>, click <strong>OK</strong>.

<img class="alignnone wp-image-188 size-full" src="http://www.synapsemanager.io//wp-content/uploads/2015/04/add_dependency2.png" alt="add_dependency2" width="1049" height="846" />

Repeat the same operation for <strong>AltBeacon beacon library</strong>.

<img class="alignnone wp-image-190 size-full" src="http://www.synapsemanager.io//wp-content/uploads/2015/04/add_dependencies3.png" alt="add_dependencies3" width="1049" height="843" />
<h2 id="init">Initialization</h2>
The core of the framework is a class called "SynapseManager", this class will be bound to your Application class and will allow you to control the communication with the CMS and receive notification of the framework events.

If you haven't already did it, you can extend the Android application class by setting the class name inside <strong>AndroidManifest.xml</strong>:
<pre><code>&lt;application
<span class="indent-1">android:name=".MyApp"&gt;</span>
...</code></pre>
We suggest to create a private instance of our SynapseFramework and a getter method for retrieving it inside your Application class.

The SynapseManager requires three parameters: a reference to your application, the client Id we provided, optionally the push_sender_id from
Google Cloud Messaging service (see <em>"Configure the Google Cloud Messaging service"</em> paragraph).

Please remember to terminate the SynapseManager on your application onTerminate() method.
<pre><code>public class MyApp extends Application {
<span class="indent-1">private static SynapseManager synapseManager;</span>
<span class="indent-1">public static SynapseManager getSynapseManager() {</span>
<span class="indent-2">return synapseManager;</span>
<span class="indent-1">}</span>
<span class="indent-1">@Override</span>
<span class="indent-1">public void onCreate() {</span>
<span class="indent-2">super.onCreate();</span>
<span class="indent-2">synapseManager = new SynapseManager(this, getString(R.string.client_id), getString(R.string.push_sender_id));</span>
<span class="indent-1">}</span>
<span class="indent-1">@Override</span>
<span class="indent-1">public void onTerminate() {</span>
<span class="indent-2">super.onTerminate();</span>
<span class="indent-2">synapseManager.onTerminate();</span>
<span class="indent-1">}</span>
}</code></pre>
<h2 id="start">Start!</h2>
Our framework need a remote configuration for working. You can tell the App to download it by calling the <strong>updateConfig()</strong> method.

The last parameter of the method is a listener that can tell you if the request has been successful or not. In case of an unsuccessful answer the
framework can still work if it has an old configuration stored from the previous session.

If you want to start looking for beacons just call the <strong>start()</strong> method.

The framework uses a listener interface for communicating with your application. Implement <strong>SynapseManagerListener</strong> in your classes to intercept and react to every event. You can find the complete events list in our documentation. <a href="http://docs.synapsemanager.io/android/"target="_blank">Documentation</a>
<pre><code>public class TestActivity extends Activity implements SynapseManagerListener {

private static final String TAG = "TestActivity";
<span class="indent-1">private TestActivity _this;</span>
<span class="indent-1">@Override</span>
<span class="indent-1">protected void onCreate(Bundle savedInstanceState) {</span>
<span class="indent-2">super.onCreate(savedInstanceState);</span>
<span class="indent-2">setContentView(R.layout.activity_main);</span>
<span class="indent-2">_this = this;</span>
<span class="indent-2">MyApp.getSynapseManager().updateConfig(new OnUpdateListener() {</span>
<span class="indent-3">@Override</span>
<span class="indent-3">public void onConfigUpdated() {</span>
<span class="indent-4">Log.d(TAG, "SDK config updated");</span>
<span class="indent-4">MyApp.getSynapseManager().addListener(_this);</span>
<span class="indent-4">MyApp.getSynapseManager().start();</span>
<span class="indent-3">}</span>
<span class="indent-3">@Override</span>
<span class="indent-3">public void onConfigRestored() {</span>
<span class="indent-4">Log.d(TAG, "SDK config restored from memory");</span>
<span class="indent-4">MyApp.getSynapseManager().addListener(_this);</span>
<span class="indent-4">MyApp.getSynapseManager().start();</span>
<span class="indent-2">}</span>
<span class="indent-2">@Override</span>
<span class="indent-2">public void onConfigError(String error) {</span>
<span class="indent-3">Log.e(TAG, "SDK config error, can't start...");</span>
<span class="indent-2">}</span>
<span class="indent-1">});</span>
}

@Override
<span class="indent-1">public void onConfigNotAvailable() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onBleNotAvailable() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onBluetoothOff() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onBluetoothOn() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onConnectionOff() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onConnectionOn() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onEnterRegion(boolean isInBackground) {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onExitRegion(boolean isInBackground) {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onBeaconEvent(Action action) {}</span>
}</code></pre>
<h2 id="users">Configure the users data</h2>
If you want the CMS to show your users data, you will need to upload the informations.

You can upload users informations by calling the uploadUserData() method of the SynapseManager, you can set some properties that will be shown also in the CMS when needed:
<ul>
	<li>"name" : the user name;</li>
	<li>"surname": the user surname;</li>
	<li>"pictureURL": the absolute path to the users picture;</li>
	<li>"reconciliationKey": an identifiers for the user. This parameter will be used to detect and merge duplicate users;</li>
</ul>
<h2 id="cloud">Configure the Google Cloud Messaging service</h2>
If you want the CMS to be able to send push messages to your App you will need some extra steps:
<h3 id="api">Configure the Google API Console</h3>
Navigate to <a href="https://console.developers.google.com/" target="_blank">Google API console</a> and login.

If you haven't already created a Google API instance for your application:
<ol>
	<li>Click <strong>Create Project</strong>;</li>
	<li>Supply a project name a click <strong>Create</strong> and create it.</li>
</ol>
Inside your Google API project:
<ol>
	<li>Once the project has been created, a page appears that displays your project ID and project number. For example, Project Number.670330094152;</li>
	<li>Copy down your project number. You will use it later on as the <strong>Push Sender ID</strong>;</li>
	<li>In the sidebar on the left, select <strong>APIs &amp; auth</strong>, in the displayed list of APIs, turn the <strong>Google Cloud Messaging for Android</strong> toggle to ON;</li>
	<li>In the sidebar on the left, select <strong>APIs &amp; auth &gt; Credentials</strong>, under <strong>Public API access</strong>, click <strong>Create new key</strong>;</li>
	<li>In the <strong>Create a new key</strong> dialog, click <strong>Server key</strong>;</li>
	<li>In the resulting configuration dialog, supply the fusion server's IP address: <strong>2001:41d0:52:cff::78e</strong>;</li>
	<li>Click <strong>Create</strong>;</li>
</ol>
<h3 id="mod">Modify the AndroidManifest.xml</h3>
Add the custom permissions, changing "mindtek.it.synapsesample" to your App bundle:
<pre><code>&lt;uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" /&gt;
&lt;permission
<span class="indent-1">android:name="mindtek.it.synapsesample.permission.C2D_MESSAGE"</span>
<span class="indent-1">android:protectionLevel="signature" /&gt;</span>
&lt;uses-permission android:name="mindtek.it.synapsesample.permission.C2D_MESSAGE" /&gt;</code></pre>
Inside the application tag add this code, changing "mindtek.it.fusionsample" to your App bundle:
<pre><code>&lt;receiver
<span class="indent-1">android:name="mindtek.synapse.push.GcmBroadcastReceiver"</span>
<span class="indent-1">android:permission="com.google.android.c2dm.permission.SEND" &gt;</span>
<span class="indent-1">&lt;intent-filter&gt;</span>
<span class="indent-2">&lt;action android:name="com.google.android.c2dm.intent.RECEIVE" /&gt;</span>
<span class="indent-2">&lt;category android:name="mindtek.it.synapsesample" /&gt;</span>
<span class="indent-1">&lt;/intent-filter&gt;</span>
&lt;/receiver&gt;</code></pre>




<h3 id="mod">Get the Push contents</h3>
Implement also the SynapsePushListener in your class to receive Push messages:
<pre><code>public class TestActivity extends Activity implements SynapseManagerListener, SynapsePushListener {

private static final String TAG = "TestActivity";
<span class="indent-1">private TestActivity _this;</span>
<span class="indent-1">@Override</span>
<span class="indent-1">protected void onCreate(Bundle savedInstanceState) {</span>
<span class="indent-2">super.onCreate(savedInstanceState);</span>
<span class="indent-2">setContentView(R.layout.activity_main);</span>
<span class="indent-2">_this = this;</span>
<span class="indent-2">MyApp.getSynapseManager().updateConfig(new OnUpdateListener() {</span>
<span class="indent-3">@Override</span>
<span class="indent-3">public void onConfigUpdated() {</span>
<span class="indent-4">Log.d(TAG, "SDK config updated");</span>
<span class="indent-4">MyApp.getSynapseManager().addListener(_this);</span>
<span class="indent-4">MyApp.getSynapseManager().processPushMessage(_this.getIntent(), _this);</span>
<span class="indent-4">MyApp.getSynapseManager().start();</span>
<span class="indent-3">}</span>
<span class="indent-3">@Override</span>
<span class="indent-3">public void onConfigRestored() {</span>
<span class="indent-4">Log.d(TAG, "SDK config restored from memory");</span>
<span class="indent-4">MyApp.getSynapseManager().addListener(_this);</span>
<span class="indent-4">MyApp.getSynapseManager().processPushMessage(_this.getIntent(), _this);</span>
<span class="indent-4">MyApp.getSynapseManager().start();</span>
<span class="indent-2">}</span>
<span class="indent-2">@Override</span>
<span class="indent-2">public void onConfigError(String error) {</span>
<span class="indent-3">Log.e(TAG, "SDK config error, can't start...");</span>
<span class="indent-2">}</span>
<span class="indent-1">});</span>
}

<span class="indent-1">@Override</span>
<span class="indent-1">public void onConfigNotAvailable() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onBleNotAvailable() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onBluetoothOff() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onBluetoothOn() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onConnectionOff() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onConnectionOn() {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onEnterRegion(boolean isInBackground) {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onExitRegion(boolean isInBackground) {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onBeaconEvent(Action action) {}</span>


<span class="indent-1">@Override</span>
<span class="indent-1">public void onGotPushContent(Action content) {}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">public void onGotPushContentError(String errorMsg) {}</span>
}</code></pre>


<h2 id="manage">Manage region messages</h2>
The CMS gives you the ability to define an enter and exit message for the region.

These events are usually available as Action from the "onBeaconEvent" method of the SynapseListener but, unlike other events, they can be received also when your App is in background.

For supporting these background notifications you will need to add some lines inside the application object of your <strong>AndroidManifest.xml</strong>:
<pre><code>&lt;receiver
<span class="indent-1">android:name="mindtek.synapse.beacons.regions.RegionBroadcastReceiver" &gt;</span>
<span class="indent-1">&lt;intent-filter&lt;</span>
<span class="indent-2">&lt;action android:name="mindtek.synapse.permission.REGION_MESSAGE" /&gt;</span>
<span class="indent-2">&lt;category android:name="android.intent.category.DEFAULT" /&gt;</span>
<span class="indent-1">&lt;/intent-filter&gt;</span>
&lt;/receiver&gt;</code></pre>
<h2 id="custom">Custom region message behavior</h2>
In case if want to code a custom behavior for the region messages you can do it by extending two classes from our framework:
<ul>
	<li>mindtek.synapse.beacons.regions .RegionBroadcastReceiver: this class receives a request from the server and start a service to manage it;</li>
	<li>mindtek.synapse.beacons.regions .RegionIntentService: receives the intent from the BroadcastReceiver and define the desired behavior.</li>
</ul>
Example:

￼<strong>RegionBroadcastReceiver</strong>
<pre><code>package mindtek.synapse.beacons.regions;
import android.content.ComponentName;
import android.content.Context;
import android.content.Intent;
import android.support.v4.content.WakefulBroadcastReceiver;
import android.util.Log;

public class MyRegionBroadcastReceiver extends RegionBroadcastReceiver {

<span class="indent-1">private static final String TAG = "MyRegionBroadcastReceiver";</span>
<span class="indent-1">@Override</span>
<span class="indent-1">public void onReceive(Context context, Intent intent) {</span>
<span class="indent-2">Log.d(TAG, "got region message!!!");</span>v

<span class="indent-2">// Explicitly specify that IntentService will handle the intent.</span>
<span class="indent-2">ComponentName comp = new ComponentName(context.getPackageName(), RegionIntentService.class.getName());</span>
<span class="indent-2">// Start the service, keeping the device awake while it is launching.</span>
<span class="indent-2">startWakefulService(context, (intent.setComponent(comp)));</span>
<span class="indent-1">}</span>
}</code></pre>
￼<strong>￼RegionIntentService</strong>
<pre><code>package mindtek.synapse.beacons.regions;

public class MyRegionIntentService extends RegionIntentService {
<span class="indent-1">private static String TAG = "MyRegionIntentService";</span>

<span class="indent-1">public RegionIntentService() {</span>
<span class="indent-2">super("RegionIntentService");</span>
<span class="indent-1">}</span>

<span class="indent-1">@Override</span>
<span class="indent-1">protected void onHandleIntent(Intent intent) {</span>
<span class="indent-2">Log.d(TAG, "processing region message request");</span>

<span class="indent-2">//... code here the desired behavior</span>

<span class="indent-2">// Release the wake lock provided by the WakefulBroadcastReceiver.</span>
<span class="indent-2">RegionBroadcastReceiver.completeWakefulIntent(intent);</span>
<span class="indent-1">}</span>
}</code></pre>
Finally set your new classes in your <strong>AndroidManifest.xml</strong>.
<pre><code>&lt;receiver
<span class="indent-1">android:name=".MyRegionBroadcastReceiver" &gt;</span>
<span class="indent-1">&lt;intent-filter&gt;</span>
<span class="indent-2">&lt;action android:name="mindtek.synapse.permission.REGION_MESSAGE" /&gt;</span>
<span class="indent-2">&lt;category android:name="android.intent.category.DEFAULT" /&gt;</span>
<span class="indent-1">&lt;/intent-filter&gt;</span>
&lt;/receiver&gt;
&lt;service android:name=".MyRegionIntentService" /&gt;</code></pre>

<h2 id="sample">Sample Project Source Code</h2>
The end results of following this guide have been packaged into a project for your convenience.

Download <a href="https://github.com/synapseTek/Synapse-Sample-Android" target="_blank">Check out our Sample App on GitHub</a>