The PAN RA Proxy 

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="ra-proxy-config" type="Lithnet.Pan.RAProxy.RAProxyConfigurationSection,Lithnet.Pan.RAProxy" />
  </configSections>

  <ra-proxy-config debug-enabled="true" username-filter="">
    <pan-api-endpoints disable-certificate-validation="true" batch-size="200" batch-wait="50">
       <!-- Note: remove any trailing equals sign from the API key. As of July 2017, this causes a 502 error from the API endpoint -->
      <pan-api-endpoint url="https://test-fw/api/" api-key="LUFRPT1Oa1lhZVlvT2JTckhTY2pRcVpiOStnRkF3OEk9WlR5NENPNEE3MGVFcVRtQ1JLTldSWGtkdC9EcVhRc3VDTW41b0R3eGlHVT0" />
    </pan-api-endpoints>

    <radius-servers>
      <radius-server host="127.0.0.1" secret="test"/>
      <radius-server host="myhost" secret="test"/>
    </radius-servers>
    <radius-client accounting-port="1813"/>
  </ra-proxy-config>

  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.6" />
  </startup>
</configuration>
```

## ra-proxy-config 
|Setting|Default value|Description|
|---|---|---|
|debug-enabled|false|Indicates whether debug messages should be logged to the event log|
|username-filter|null|If specified, contains a regular expression that can be used to filter and discard incoming accounting messages based on the username|

## pan-api-endpoints
|Setting|Default value|Description|
|---|---|---|
|disable-certificate-validation|false|Disables validation of the certificate on the Palo Alto firewall API endpoint. Should be used only for troubleshooting purposes|
|batch-size|200|Specifies the maximum number of user-id updates to send in a single message to the firewall|
|batch-wait|50|Specifies the maximum amount of time (in milliseconds) to wait for a full batch up to the amount of batch-size, before sending whatever updates are in the queue|

## pan-api-endpoint
A pan-api-endpoint element should be created for each firewall in a redundant configuration. If one endpoint is down, the service will fail over to the next endpoint in the list. The firewalls must be participating in the same farm, and this cannot be used to update multiple different firewall sets.

|Setting|Description|
|---|---|
|url|The URL endpoint|
|api-key|The API key issued from the firewall|

The API key can be obtained using the following command. See the PA firewall documentation for more information 
```
https://firewall/api/?type=keygen&user=username&password=password
```

## radius-servers 
Each RADIUS server that will be submitting accounting updates to this service need to be configured with a separate `<radius-server>` element.

## radius-server
|Setting|Description|
|---|---|
|host|The IP address or hostname of the remote RADIUS server|
|secret|The shared secret configured on the remote RADIUS server|

## radius-client
|Setting|Default value|Description|
|---|---|---|
|accounting-port|1813|This setting allows you to change the port that the proxy listens on. This is useful if you want to run the proxy service on the same host as an NPS server that is also listening for accounting requests|