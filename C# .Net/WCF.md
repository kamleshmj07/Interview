# WCF (Windows Communication Foundation)

See also: [ASP.NET_and_MVC.md](ASP.NET_and_MVC.md) (Web API / REST), [DotNet_Framework.md](DotNet_Framework.md).

---

## 1. Overview

### Q: What is WCF?
*WCF and its contracts asked at: Deloitte*
- An SDK for developing and deploying services.
- Microsoft's implementation of a set of industry standards for interoperable service interactions, type conversions, marshalling and protocol management.
- WCF clients can interoperate with non-WCF services and vice versa.
- A unification technology that unites:
  1. .NET Remoting
  2. MSMQ
  3. Web services
  4. COM+
- Steps to use WCF:
  1. Create a service (WCF library with service configuration).
  2. Host the service (Website → WCF Service → `.svc` → code-behind).
  3. Consume the service (Add Service Reference, i.e. the WSDL link).

### Q: What is SOA?
- **Services**: independent business functionality; able to describe themselves; centralised repository/hosting.
- **Messages**: standard XML, SOAP (Microsoft web services).
- Benefits: loose coupling, describe and discover, interoperability.

### Services
- A service is a unit of functionality exposed to the world.
- A service-oriented application aggregates services into a single logical application, the way a component-oriented application aggregates components and an object-oriented application aggregates objects.

### Messages
- Client and service interact by sending and receiving messages.
- Messages go from client to service directly or via intermediaries such as Azure Service Bus.
- WCF uses SOAP messages, independent of the transport protocol.

### Addresses
- Every WCF service has a unique address.
- An address provides two elements: **location** and **transport protocol**.
- Format: `[transport]://[machine or domain][:optional port]/[optional URI]`
- Transports supported out of the box:

| Transport | Example / note |
|---|---|
| HTTP/HTTPS | `http://localhost:80/MyService`, `https://localhost:443/MyService` — two HTTP addresses can share a port, even on the same machine. |
| TCP | `net.tcp://localhost:808/MyService` — two TCP addresses can share a port. |
| IPC | |
| MSMQ | |
| Service Bus | |
| WebSocket | |
| UDP | |

---

## 2. Contracts

### Q: What are the different contracts in WCF?
A contract is a platform-neutral, standard way of describing what the service does.

| Contract | Applied to | Purpose |
|---|---|---|
| `[ServiceContract]` | Service interface | Exposes a CLR interface/class as a WCF contract. |
| `[OperationContract]` | Service method | Members are not exposed unless explicitly tagged with this. |
| `[DataContract]` | Complex type | Lets the type be passed to/from an operation. |
| `[DataMember]` | Member of a data contract | Marks the member as exposed. |
| `[FaultContract]` | Operation | Describes errors raised by the service and how they are propagated to clients. |
| Message contract | Message type | Passes messages in a specific format. |

- Implementation constraint: avoid parameterised constructors on the service class; WCF only uses the default constructor.

### Q: Message contracts
- WCF uses SOAP messages. Message contracts let you customise the message header and define security for the header and body.
- If a type has both a message contract and a data contract, the operation accepts only the message contract.
- Rules:
  1. When a message contract type is a parameter, the operation can take only one parameter.
     ```csharp
     [OperationContract]
     void SaveEmployeeDetails(EmployeeDetails emp);
     ```
  2. The operation must return either a message contract type or nothing.
     ```csharp
     [OperationContract]
     EmployeeDetails GetEmployeeDetails();
     ```
  3. The operation accepts and returns only message contract types; other data types are not allowed.
     ```csharp
     [OperationContract]
     EmployeeDetails ModifyEmployeeDetails(EmployeeDetails emp);
     ```
- `MessageHeaderArray` attribute: http://wcftutorial.net/MessageHeaderArray-Attribute.aspx

---

## 3. Endpoints & Bindings

### Q: What is an endpoint?
- A WCF service is a program that exposes a collection of endpoints. Each endpoint is a portal for communicating with the world.
- **ABC** of an endpoint:
  - **A**ddress – URL pointing to the service (e.g. `192.168.10.10`)
  - **B**inding – protocol used: SOAP over HTTP, binary over TCP (`http`, `net.tcp`, `net.pipe`, `net.msmq`)
  - **C**ontract – interfaces and methods

Service configuration:
```xml
<system.serviceModel>
    <services>
        <service name="MulService">
            <endpoint address="http://xxxxx" binding="MyBinding"
                      contract="MulServiceLibrary.IMulService"
                      behaviorConfiguration="MyBehavior" />
        </service>
    </services>
    <behaviors>
        <serviceBehaviors>
            <behavior name="MyBehavior">
                <serviceMetadata httpGetEnabled="true" />
            </behavior>
        </serviceBehaviors>
    </behaviors>
</system.serviceModel>
```
```xml
<system.serviceModel>
    <services>
        <service name="WcfServiceAppDemo.TimeService">
            <endpoint contract="WcfServiceAppDemo.ITimeService" binding="wsHttpBinding" address="" />
        </service>
    </services>
</system.serviceModel>
```
Client configuration:
```xml
<system.serviceModel>
    <bindings>
        <basicHttpBinding>
            <binding name="BasicHttpBinding_ITimeService" />
        </basicHttpBinding>
    </bindings>
    <client>
        <endpoint address="http://localhost:1134/TimeService.svc" binding="basicHttpBinding"
                  bindingConfiguration="BasicHttpBinding_ITimeService"
                  contract="TimeServiceReference.ITimeService"
                  name="BasicHttpBinding_ITimeService" />
    </client>
</system.serviceModel>
```

### Q: What is a binding?
*Different bindings asked at: Crimson Interactive*
- Defines the channel used to communicate with the endpoint.
- Messages flow through these stages:
  1. **Protocol channel**
     - Transaction protocol – run logic inside a transaction.
     - Reliable messaging – receive acknowledgement from the service.
     - Security protocol – transport security and message security.
  2. **Transport channel**
     - Message encoder – encode and send messages.
     - Transport protocol – the protocol chosen for sending messages.
- Frequently used in projects: `http`, `wsHttp`, `net.tcp`.
- Watch Manzoor's WCF series: P012 Binding in Config, P013 Binding in Code, P014 Other Important Binding Properties.
- http://www.wcftutorial.net/EndPoint.aspx

### Q: Types of bindings
1. **BasicHttpBinding**
   - HTTP transport, text/XML encoding by default. SOAP over HTTP/HTTPS.
   - Security disabled by default.
   - No WS-* support (WS-Addressing, WS-Security, WS-ReliableMessaging).
2. **WSHttpBinding**
   - Secure, reliable, interoperable binding for non-duplex service contracts.
   - Supports WS-* and distributed transactions with reliable, secure sessions using SOAP security.
   - HTTP and HTTPS transport.
   - Reliable sessions disabled by default.
3. **WSDualHttpBinding**
   - Same as WSHttpBinding but supports **duplex** services, where the service can call the client back.
   - Reliable sessions enabled by default. Supports SOAP intermediaries.
4. **NetTcpBinding** – TCP.

### Q: What is WS-*?
Shorthand for the many web service messaging specifications, e.g.:
WS-Security, WS-SecureConversation, WS-Federation, WS-Authorization, WS-Policy, WS-Trust, WS-Privacy, WS-Test.

---

## 4. Hosting

### Q: How is a WCF service hosted?
- Every WCF service is hosted in a Windows process called the **host process**.
  1. A single host process can host multiple services.
  2. The same service type can be hosted in multiple host processes.
  3. The host process can also be the client process, but a separate process is recommended for fault and security isolation.
- **In-process (in-proc) hosting**: the host process is the client process; the developer provides the host.
- **Self-hosting**: you write C# code to host the service; used for debugging.
- **IIS hosting**
  - Advantage: the host process launches on the first client request, and IIS manages its lifecycle.
  - Disadvantage: IIS allows only HTTP.
  - Requires a virtual directory under IIS and an `.svc` file. (Service code can be inlined in the `.svc` file, but this is not advisable.)
  - The service's base address must be the address of the `.svc` file.

### Q: Service Library vs Service Application
- **Service Library**: contains the interfaces and classes.
- **Service Application**: contains the Service Library DLL and hosts it through endpoints.

---

## 5. Instance Management

### Q: What are the instance modes in WCF?
1. **Per-Call** – a new service instance per client request, disposed after the response is sent. http://www.wcftutorial.net/Per-Call-Service.aspx
2. **Per-Session** – a dedicated service instance per client proxy.
3. **Singleton** – all clients connect independently to the same single instance.
- Configure with the `ServiceBehavior` attribute:
  ```csharp
  [ServiceBehavior(InstanceContextMode = InstanceContextMode.Single)]
  ```

### Q: Instance deactivation
- The service instance is hosted in a **context**.
- A session correlates client messages not to the service instance, but to the context on the host.
- When a session starts the host creates a new context; when it ends the context is terminated.
- By default the context's lifetime equals the instance's lifetime.
- For optimisation, WCF can deactivate the instance separately from its context:
  - `ReleaseInstanceMode.None`
  - `ReleaseInstanceMode.BeforeCall`
  - `ReleaseInstanceMode.AfterCall`
  - `ReleaseInstanceMode.BeforeAndAfterCall`

---

## 6. Azure Service Bus
- An indispensable tool for developers building connected systems on any platform. It has grown into a fully fledged connectivity platform with a diverse feature set.

---

## 7. More WCF Questions

### Q: How do you handle concurrency in WCF?
*Asked at: Crimson Interactive*
- Set `ConcurrencyMode` on `[ServiceBehavior]`:
  - **Single** (default) – one thread at a time per instance; WCF locks for you.
  - **Reentrant** – single thread, but the lock is released during outgoing calls (needed for callbacks).
  - **Multiple** – many threads at once; **you** must synchronise shared state (`lock`, concurrent collections).
- It works together with `InstanceContextMode`: e.g. Per-Call + Single is safe by design; Singleton + Multiple needs careful locking.
- Throttling (`serviceThrottling`: max concurrent calls/sessions/instances) limits load.
```csharp
[ServiceBehavior(InstanceContextMode = InstanceContextMode.Single,
                 ConcurrencyMode = ConcurrencyMode.Multiple)]
```

### Q: Transaction propagation in WCF
- Lets a client's transaction flow into the service, so both commit or roll back together.
- Steps:
  1. A binding that supports transactions with `transactionFlow="true"` (wsHttp, netTcp, netNamedPipe).
  2. `[TransactionFlow(TransactionFlowOption.Allowed | Mandatory)]` on the operation contract.
  3. `[OperationBehavior(TransactionScopeRequired = true)]` on the implementation.
  4. The client calls inside a `TransactionScope` and calls `Complete()`.

### Q: `FaultContract` details
- WCF doesn't send .NET exceptions to clients (security, interoperability); it sends **SOAP faults**.
- Define a data contract for the error, declare it on the operation, and throw `FaultException<T>`.
```csharp
[DataContract] public class ServiceError { [DataMember] public string Message { get; set; } }

[OperationContract]
[FaultContract(typeof(ServiceError))]
int Divide(int a, int b);

// implementation
if (b == 0)
    throw new FaultException<ServiceError>(new ServiceError { Message = "Divide by zero" }, "Divide by zero");
```
- The client catches `FaultException<ServiceError>`.
- Unhandled exceptions fault the channel (`includeExceptionDetailInFaults` is for debugging only).

### Q: What are named pipes?
*Asked at: Crimson Interactive*
- An OS mechanism for **inter-process communication on the same machine**.
- WCF `NetNamedPipeBinding` (`net.pipe://localhost/MyService`) is the fastest, most secure binding, but works **only on the same machine**.

### Q: When do we use `net.tcp` binding?
*Asked at: Crimson Interactive*
- For **WCF-to-WCF communication across machines on an intranet**. It uses binary encoding over TCP, so it's much faster than HTTP.
- Supports transactions, reliable sessions, security and duplex.
- Not interoperable with non-.NET clients, and often blocked by firewalls, so it's not for the public internet.

### Q: What is dual HTTP binding?
*Asked at: Crimson Interactive*
- `WSDualHttpBinding` supports **duplex** communication over HTTP: the service can call back the client through a callback contract.
- It uses two HTTP channels, one for each direction, since HTTP itself is request/response.
- Reliable sessions are on. Not suitable through NAT/firewalls when the client can't accept incoming connections.

### Q: How do you write RESTful APIs in WCF?
*Asked at: Crimson Interactive*
- Use `webHttpBinding` with the `webHttp` endpoint behaviour, and decorate operations with `[WebGet]` / `[WebInvoke]`:
```csharp
[ServiceContract]
public interface IProductService
{
    [OperationContract]
    [WebGet(UriTemplate = "products/{id}", ResponseFormat = WebMessageFormat.Json)]
    Product GetProduct(string id);

    [OperationContract]
    [WebInvoke(Method = "POST", UriTemplate = "products",
               RequestFormat = WebMessageFormat.Json, ResponseFormat = WebMessageFormat.Json)]
    void AddProduct(Product p);
}
```
```xml
<endpoint address="" binding="webHttpBinding" contract="IProductService" behaviorConfiguration="web" />
<endpointBehaviors><behavior name="web"><webHttp /></behavior></endpointBehaviors>
```
- For new work, Web API / ASP.NET Core is preferred over WCF REST.

### Q: Security features in web services; communicating securely through a web service
*Asked at: Deloitte*
- **Transport security** – HTTPS/SSL encrypts the channel point-to-point. Fast and simple.
- **Message security** – WS-Security encrypts/signs the SOAP message itself, so it stays protected through intermediaries.
- `TransportWithMessageCredential` combines both.
- **Authentication** – Windows, username/password, X.509 certificates, tokens (OAuth/JWT for REST).
- **Authorisation** – roles, claims, `PrincipalPermission`.
- Also: input validation, never exposing exception details, throttling, API keys and logging.

### Q: Consuming a web service without WSDL
- Without metadata, you can't run "Add Service Reference", but you can still call the service:
  - **WCF**: share the **contract interface** (a common DLL) and create the proxy with `ChannelFactory<T>`:
    ```csharp
    var factory = new ChannelFactory<ICalcService>(new BasicHttpBinding(),
                      new EndpointAddress("http://server/CalcService.svc"));
    ICalcService proxy = factory.CreateChannel();
    int sum = proxy.Add(2, 3);
    ```
  - **SOAP**: hand-craft the SOAP envelope and POST it with `HttpClient` (set the `SOAPAction` header).
  - **REST**: just call the URL with `HttpClient` — REST needs no WSDL.

---

## Good reads
- http://www.wcftutorial.net/
- *Programming WCF Services*, 4th Edition
  - Chapter 1, WCF Essentials, p. 14 – The Web.config file
  - Chapter 1, WCF Essentials, p. 15 – Self-hosting
