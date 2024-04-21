## Load database
Load the database by using a path to the local database file on the system:

```
DatabaseReader databaseReader = new DatabaseReaderBuilder()
         .databasePath(DATABASE_PATH)
         .build();

Optional<GeolocationData> optional = databaseReader.resolveIp("101.98.226.225");
```

Load database by using an InputStream from the local database file.
```
InputStream inputStream = new FileInputStream(DATABASE_PATH);
DatabaseReader databaseReader = new DatabaseReaderBuilder()
         .databaseInputStream(inputStream)
         .build();

Optional<GeolocationData> optional = databaseReader.resolveIp("101.98.226.225");
```

Load the database by utilizing the provided license key, which will automatically download, store, and load the latest version of the database.
```
DatabaseReader databaseReader = new DatabaseReaderBuilder()
         .databaseLicenseKey("your-database-license-key")
         .databaseDownloadLocation("path/to/download/database")
         .build();

Optional<GeolocationData> optional = databaseReader.resolveIp("101.98.226.225");
```

The same applies to the proxy database. Like the IP database, the proxy database can be loaded from an input stream or using only a license key.

Database path:
```
ProxyDatabaseReader proxyDatabaseReader = new ProxyDatabaseReaderBuilder()
         .databasePath(DATABASE_PATH)
         .build();

Optional<ProxyData> optional = proxyDatabaseReader.resolveProxy("101.98.226.225");
```

License key:
```
ProxyDatabaseReader proxyDatabaseReader = new ProxyDatabaseReaderBuilder()
        .databaseLicenseKey("your-database-license-key")
        .databaseDownloadLocation("path/to/download/database")
        .build();

Optional<ProxyData> optional = proxyDatabaseReader.resolveProxy("101.98.226.225");
```

## IP Lookup
To perform an IP address lookup after successfully downloading and loading the database into memory, refer to the given example:

```
Optional<GeolocationData> optionalGeoData = databaseReader.resolveIp("101.98.226.225");
if (optionalGeoData .isPresent()) {
     GeolocationData geolocationData = optional.get();
     InternetServiceProvider internetServiceProvider = geolocationData.getInternetServiceProvider();
     LocationInfo locationInfo = geolocationData.getLocationInfo();
     Proxy proxy = geolocationData.getProxy();

     String geodatabaseBuild = geolocationData.getGeoDatabaseBuild();
     String geodatabaseName = geolocationData.getGeoDatabaseName();
}
```

## Proxy Lookup
To perform a proxy address lookup after successfully downloading and loading the database into memory, refer to the given example:

```
Optional<ProxyData> optional = proxyDatabaseReader.resolveProxy("101.98.226.225");
if (optional.isPresent()) {
     ProxyData proxyData = optional.get();

     System.out.println(proxyData.getProxyType());
     System.out.println(proxyData.getIpAddress());
     System.out.println(proxyData.getSubnet());
}
```

## IP Address override using SDK
The IpAtlas Reader SDK supports an IP address override. If the override is set, it will be checked before executing a lookup on the database. It's important to note that the override is done by the requested IP address, not by the subnet.

```
GeolocationData overrideLocation = ...
databaseReader.addOverride(overrideLocation);
Optional<GeolocationData> optionalGeoData = databaseReader.resolveIp("101.98.226.225");

// overrideLocation and optionalGeoData.get() should point to the same location.
```