Welcome to the JBOSSFUSE...
-----------------------------------------------------------------------------
<pre>
1)Workbench has not been created yet” error in eclipse plugin programming"

Sol)Go to the Run configuration -> Remove all the target platform jars.
Click on add required bundles.
Check the org.apache.felix.gogo.runtime, org.apache.felix.gogo.shell, org.eclipse.equinox.console, org.eclipse.osgi and your jar file.
The last and important step. Go to Setting-> check the checkbox of "Clear the configuration area before launching".
Run the OSGi application now.
Also make sure ,u had below bundles:javax.servlet
org.apache.felix.gogo.runtime
org.eclipse.osgi.services
</pre>
2)

