Here is the documentation for the public methods in the DatabaseReader class:  

*  `public Optional<GeolocationData> resolveIp(String remoteIpAddress)`  
This method is used to resolve a given IP address to a GeolocationData object. It first checks if there is an override for the given IP address in the override map. If an override exists, it is returned. If no override exists, the method attempts to resolve the IP address using the IP database.  
**Parameters:**  
`remoteIpAddress`: The IP address to be resolved. Returns: An Optional containing the GeolocationData object for the given IP address, or an empty Optional if the IP address cannot be resolved.  

***

* `public String getDatabaseName()`  
This method is used to retrieve the name of the database.  
Returns: A string representing the name of the database.

***

* `public void addOverride(GeolocationData geolocationData)`  
This method is used to add a `GeolocationData` object to the override map. If the `GeolocationData` object is not null, it is added to the map with the requested address as the key.  
**Parameters:**  
`geolocationData`: The GeolocationData object to be added to the override map.

***

* `public GeolocationData getOverrideForIpAddress(String ipAddress)`  
This method is used to retrieve the `GeolocationData` object for the given IP address from the override map.  
**Parameters:**  
`ipAddress`: The IP address for which the GeolocationData object is to be retrieved.  
Returns: The `GeolocationData` object for the given IP address, or null if no override exists for the IP address.

***

