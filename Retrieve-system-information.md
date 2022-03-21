## Java

---

Arcticles:

Oracle

[Java docs : **Class InetAddress**](https://docs.oracle.com/javase/7/docs/api/java/net/InetAddress.html)

- represents an Internet Protocol (IP) address

[Java docs : **Class NetworkInterface**](https://docs.oracle.com/javase/7/docs/api/java/net/NetworkInterface.html)

- This class represents a Network Interface made up of a name, and a list of IP addresses assigned to this interface. It is used to identify the local interface on which a multicast group is joined.

****[Getting OS-level system information using Java](https://findnerd.com/list/view/Getting-OS-level-system-information-using-Java/20881/) :**

- following : current disk space used, CPU utilisation and memory used in the underlying OS
    - runtime access

```java
public class GetInfo {
    public static void main(String[] args) {
        /* Number of processors or cores available to the JVM */
        System.out.println("Available processors (cores): "
                + Runtime.getRuntime().availableProcessors());
        /* Amount of free memory available to the JVM */
        System.out.println("Free memory (Mega Bytes): "
                + Runtime.getRuntime().freeMemory() / (1024 * 1024));
        /* This will return Long.MAX_VALUE if there is no preset limit */
        long maxMemory = Runtime.getRuntime().maxMemory() / (1024 * 1024);
        /* Maximum amount of memory the JVM will attempt to use */
        System.out.println("Maximum memory (Mega Bytes): "
                + (maxMemory == Long.MAX_VALUE ? "no limit" : maxMemory));
        /* Total memory available to the JVM */
        System.out.println("Total memory available to JVM (Mega Bytes): "
                + Runtime.getRuntime().totalMemory() / (1024 * 1024));
        /* Get a list of all filesystem roots on this system */
        File[] roots = File.listRoots();
        /* For each filesystem root, print some info */
        for (File root : roots) {
            System.out.println("File system root: " + root.getAbsolutePath());
            System.out.println("Total space (Mega Bytes): "
                    + root.getTotalSpace() / (1024 * 1024));
            System.out.println("Free space (Mega Bytes): "
                    + root.getFreeSpace() / (1024 * 1024));
            System.out.println("Usable space (Mega Bytes): "
                    + root.getUsableSpace() / (1024 * 1024));
        }   
    }
}
```

[**Get OS-level system information](https://m.editcode.net/forum.php?mod=viewthread&tid=233766&extra=page%3D1&mobile=1) :**

- java.lang.management package ; more info than info from Runtime; only gives access to time the CPU spent in your process ; e.g.:
    - heap memory
    - CPU usage
- There's a Java project that uses JNA (so no native libraries to install) and is in active development. It currently supports Linux, OSX, Windows, Solaris and FreeBSD and provides RAM, CPU, Battery and file system information. https://github.com/oshi/oshi

****[How to get System Information in Java :](https://www.websparrow.org/java/how-to-get-system-information-in-java)****

- system IP address, MAC address and Hostname
- import java.net.InetAddress;
- IP address JDK1.0.2 :

```java
try {
	InetAddress inetAddress = InetAddress.getLocalHost();

	String ipAddress = inetAddress.getHostAddress();
	System.out.println("IP address: " + ipAddress);

} catch (Exception e) {
	e.printStackTrace();
}
```

- Host Name:

```java
try {
	InetAddress inetAddress = InetAddress.getLocalHost();

	String hostName = inetAddress.getHostName();
	System.out.println("Host Name: " + hostName);
			
} catch (Exception e) {
	e.printStackTrace();
}
```

- MAC address:

```java
try {
	InetAddress inetAddress = InetAddress.getLocalHost();
	NetworkInterface networkInterface = NetworkInterface.getByInetAddress(inetAddress);
			
	byte[] macAddress = networkInterface.getHardwareAddress();
	StringBuilder stringBuilder = new StringBuilder();
			
	for (int i = 0; i < macAddress.length; i++) {
				
		stringBuilder.append(String.format("%02X%s", macAddress[i], (i < macAddress.length - 1) ? "-" : ""));
	}
			
	System.out.println("MAC address : " + stringBuilder.toString());

} catch (Exception e) {
	e.printStackTrace();
}
```

## Terminal

[**Microsoft command line args**](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/systeminfo)

- info of comp. and OS incl. config. security, product id & harware (s.a. ram, disk space).

```powershell
systeminfo [/s <computer> [/u <domain>\<username> [/p <password>]]] [/fo {TABLE | LIST | CSV}] [/nh]
```

   ![System info parameters](https://github.com/team7mysupermon/Mysupermon_comment_plugin_team7/blob/main/wiki_images/retrieve_system_information/retrieve_system_information_1.png)

**[Get System information from command line using Systeminfo command](https://www.windows-commandline.com/system-information-systeminfo-command/)**

- command ***Systeminfo***
    - Computer name,
    - OS version,
    - OS configuration,
    - OS type,
    - Install Date,
    - System uptime data,
    - BIOS version,
    - Available physical memory,
    - Processor model,
    - Hotfixes installed,
    - Network cards information,
    - Domain name of the computer,
    - System Locale,
    - Time Zone
    - ...

## Postgresql

**[docs : System Information Functions](https://www.postgresql.org/docs/9.0/functions-info.html)**

- functions that extract session and system information

   ![SQL functions for extracting session and system information](https://github.com/team7mysupermon/Mysupermon_comment_plugin_team7/blob/main/wiki_images/retrieve_system_information/retrieve_system_information_2.png)

(The `current_user` is the user identifier that is applicable for permission checking.)

- explanation and examples : [https://www.w3resource.com/PostgreSQL/postgresql-system-information-functions.php](https://www.w3resource.com/PostgreSQL/postgresql-system-information-functions.php)

## MYSQLSERVER in Xamarin

**[How to retrieve a data using System.Data.Sqlclient](https://social.msdn.microsoft.com/Forums/en-US/7729299e-0599-4927-9d62-9786073b32eb/how-to-retrieve-a-data-using-systemdatasqlclient?forum=xamarinandroid)**

- sql.data.client

```csharp
string updateQuery = "UPDATE DATATABLE SET activated = 1 WHERE THEDATA = @DATA"; 
SqlCommand cmd = new SqlCommand(updateQuery, sqlConn); 
cmd.Parameters.AddWithValue("@DATA", DATA); sqlConn.Open(); 
cmd.ExecuteNonQuery(); 
await DisplayAlert("Alert", "GOOD JOB", "OK");
```