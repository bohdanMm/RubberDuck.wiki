# Overview
This page contains the application threat model and detected threats report for JustEatIt project.  
The model was created with [Microsoft Threat Modeling Tool](https://aka.ms/threatmodelingtool).  
Threat model can be found [here](https://github.com/bohdanMm/RubberDuck/blob/master/doc/threat_model.tm7) and HTML version of the report can be found [here](https://github.com/bohdanMm/RubberDuck/blob/master/doc/threat_report.htm).

## Threat Modeling Report

**Threat Model Name:** JustEatIt Threat Model  
**Owner:** Ihor Bandurovych  
**Reviewer:** Bohdan Mykhalchuk  
**Contributors:** Vasylyna Tarnavska, Vadym Skrypets  
**Description:** A web application for nutrition planning, hosted on Azure.  

### Threat Model Summary:


<table>
  <tr> <td>Not Started</td> <td>0</td> </tr>
  <tr> <td>Not Applicable</td> <td>2</td> </tr>
  <tr> <td>Needs Investigation</td> <td>20</td> </tr>
  <tr> <td>Mitigation Implemented</td> <td>2</td> </tr>
  <tr> <td>Total</td> <td>24</td> </tr>
  <tr> <td>Total Migrated</td> <td>0</td> </tr>
</table>
	
	
## 	Threat Diagram

![Threat Diagram](https://github.com/bohdanMm/RubberDuck/blob/master/doc/img/threat_diagram.png)


### 	Interaction: API Request

![API Request](https://github.com/bohdanMm/RubberDuck/blob/master/doc/img/threat_interaction_01.png)

**1. An adversary may block access to the application or API hosted on JustEatIt REST API through a denial of service attack**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Denial of Service</td> </tr>
  <tr> <td>Description</td> <td>An adversary may block access to the application or API hosted on JustEatIt REST API through a denial of service attack</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Network level denial of service mitigations are automatically enabled as part of the Azure platform (Basic Azure DDoS Protection). Implement application level throttling (e.g. per-user, per-session, per-API) to maintain service availability and protect against DoS attacks. Leverage Azure API Management for managing and protecting APIs.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**2. An adversary may gain long term persistent access to related resources through the compromise of an application identity**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain long term persistent access to related resources through the compromise of an application identity</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Store secrets in secret storage solutions where possible, and rotate secrets on a regular cadence. Use Managed Service Identity to create a managed app identity on Azure Active Directory and use it to access AAD-protected resources.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**3. An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that only trusted origins are allowed if CORS is being used. </td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

### 	Interaction: API Response

![API Response](https://github.com/bohdanMm/RubberDuck/blob/master/doc/img/threat_interaction_02.png)

**4. An adversary may block access to the application or API hosted on JustEatIt WebUI through a denial of service attack**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Denial of Service</td> </tr>
  <tr> <td>Description</td> <td>An adversary may block access to the application or API hosted on JustEatIt WebUI through a denial of service attack</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Network level denial of service mitigations are automatically enabled as part of the Azure platform (Basic Azure DDoS Protection). Implement application level throttling (e.g. per-user, per-session, per-API) to maintain service availability and protect against DoS attacks. Leverage Azure API Management for managing and protecting APIs.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**5. An adversary may gain long term persistent access to related resources through the compromise of an application identity**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain long term persistent access to related resources through the compromise of an application identity</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Store secrets in secret storage solutions where possible, and rotate secrets on a regular cadence. Use Managed Service Identity to create a managed app identity on Azure Active Directory and use it to access AAD-protected resources.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**6. An adversary may gain unauthorized access to JustEatIt WebUI due to weak network configuration**

<table>
  <tr> <td>State</td> <td>Not Applicable</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain unauthorized access to JustEatIt WebUI due to weak network configuration</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Restrict access to Azure App Service to selected networks (e.g. IP whitelisting, VNET integrations).</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**7. An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that only trusted origins are allowed if CORS is being used.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

### 	Interaction: DB Query

![DB Query](https://github.com/bohdanMm/RubberDuck/blob/master/doc/img/threat_interaction_03.png)

**8. An adversary can gain long term, persistent access to an Azure Postgres DB instance through the compromise of local user account password(s)**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary can gain long term, persistent access to  PostgreSQL instance through the compromise of local user account password(s).</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>It is recommended to rotate user account passwords (e.g. those used in connection strings) regularly, in accordance with your organization's policies. Store secrets in a secret storage solution (e.g. Azure Key Vault).</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

### 	Interaction: DB Query Result

![DB Query Result](https://github.com/bohdanMm/RubberDuck/blob/master/doc/img/threat_interaction_04.png)

**9. An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that only trusted origins are allowed if CORS is being used.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**10. An adversary may gain long term persistent access to related resources through the compromise of an application identity**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain long term persistent access to related resources through the compromise of an application identity</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Store secrets in secret storage solutions where possible, and rotate secrets on a regular cadence. Use Managed Service Identity to create a managed app identity on Azure Active Directory and use it to access AAD-protected resources.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**11. An adversary may block access to the application or API hosted on JustEatIt REST API through a denial of service attack**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Denial of Service</td> </tr>
  <tr> <td>Description</td> <td>An adversary may block access to the application or API hosted on JustEatIt REST API through a denial of service attack</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Network level denial of service mitigations are automatically enabled as part of the Azure platform (Basic Azure DDoS Protection). Implement application level throttling (e.g. per-user, per-session, per-API) to maintain service availability and protect against DoS attacks. Leverage Azure API Management for managing and protecting APIs.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

### 	Interaction: HTTPS Request

![HTTPS Request](https://github.com/bohdanMm/RubberDuck/blob/master/doc/img/threat_interaction_05.png)

**12. An adversary can gain unauthorized access to resources in an Azure subscription**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary can gain unauthorized access to resources in Azure subscription. The adversary can be either a disgruntled internal user, or someone who has stolen the credentials of an Azure subscription.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable fine-grained access management to Azure Subscription using RBAC.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Design</td> </tr>
</table>

**13. An adversary may spoof an Azure administrator and gain access to Azure subscription portal**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Spoofing</td> </tr>
  <tr> <td>Description</td> <td>An adversary may spoof an Azure administrator and gain access to Azure subscription portal if the administrator's credentials are compromised.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable fine-grained access management to Azure Subscription using RBAC. Enable Azure Multi-Factor Authentication for Azure Administrators.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Design</td> </tr>
</table>

**14. An adversary may block access to the application or API hosted on JustEatIt WebUI through a denial of service attack**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Denial of Service</td> </tr>
  <tr> <td>Description</td> <td>An adversary may block access to the application or API hosted on JustEatIt WebUI through a denial of service attack</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Network level denial of service mitigations are automatically enabled as part of the Azure platform (Basic Azure DDoS Protection). Implement application level throttling (e.g. per-user, per-session, per-API) to maintain service availability and protect against DoS attacks. Leverage Azure API Management for managing and protecting APIs. </td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**15. An adversary may gain long term persistent access to related resources through the compromise of an application identity**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary may gain long term persistent access to related resources through the compromise of an application identity</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Store secrets in secret storage solutions where possible, and rotate secrets on a regular cadence. Use Managed Service Identity to create a managed app identity on Azure Active Directory and use it to access AAD-protected resources.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**16. An adversary may gain unauthorized access to JustEatIt WebUI due to weak network configuration**

<table>
  <tr> <td>State</td> <td>Not Applicable</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>	An adversary may gain unauthorized access to JustEatIt WebUI due to weak network configuration</td> </tr>
  <tr> <td>Justification</td> <td>Frontend part of application is supposed to be public-accessible</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Restrict access to Azure App Service to selected networks (e.g. IP whitelisting, VNET integrations).</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>


**17. Attacker can steal user session cookies due to insecure cookie attributes**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Information Disclosure</td> </tr>
  <tr> <td>Description</td> <td>Attacker can steal user session cookies due to insecure cookie attributes</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Applications available over HTTPS must use secure cookies. All HTTP based applications should specify http only for cookie definition.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**18. An adversary can deny performing actions against JustEatIt WebUI due to lack of auditing, leading to repudiation issues**

<table>
  <tr> <td>State</td> <td>Mitigation Implemented</td> </tr>
  <tr> <td>Priority</td> <td>Medium</td> </tr>
  <tr> <td>Category</td> <td>Repudiation</td> </tr>
  <tr> <td>Description</td> <td>An adversary can deny performing actions against JustEatIt WebUI due to lack of auditing, leading to repudiation issues</td> </tr>
  <tr> <td>Justification</td> <td>Added monitoring</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Implement application level auditing and logging, especially for sensitive operations, like accessing secrets from secrets storage solutions. Other examples include user management events like successful and failed user logins, password resets, password changes, account lockouts and user registrations.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**19. An adversary can fingerprint an Azure web application or API by leveraging server header information**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>Medium</td> </tr>
  <tr> <td>Category</td> <td>Information Disclosure</td> </tr>
  <tr> <td>Description</td> <td>An adversary can fingerprint an Azure web application or API by leveraging server header information</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Remove standard server headers to avoid fingerprinting.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**20. An adversary can read sensitive data by sniffing or intercepting traffic to JustEatIt WebUI**

<table>
  <tr> <td>State</td> <td>Mitigation Implemented</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Tampering</td> </tr>
  <tr> <td>Description</td> <td>An adversary can read sensitive data by sniffing or intercepting traffic to JustEatIt WebUI</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Configure SSL certificate for custom domain in Azure App Service. Force all HTTP traffic to the app service to be over HTTPS by enabling the HTTPS only option on the instance. Enable HTTP Strict Transport Security (HSTS).</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>


**21. An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>	An adversary may perform action(s) on behalf of another user due to lack of controls against cross domain requests</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that only trusted origins are allowed if CORS is being used.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>

**22. An adversary may be able to perform action(s) on behalf of another user due to lack of controls against cross domain requests**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Spoofing</td> </tr>
  <tr> <td>Description</td> <td>An adversary may be able to perform action(s) on behalf of another user due to lack of controls against cross domain requests</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Ensure that authenticated pages incorporate UI Redressing or clickjacking defences. Mitigate against Cross-Site Request Forgery (CSRF) attacks.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Implementation</td> </tr>
</table>


### 	Interaction: HTTPS Response

![HTTPS Response](https://github.com/bohdanMm/RubberDuck/blob/master/doc/img/threat_interaction_06.png)

**23. An adversary can gain unauthorized access to resources in an Azure subscription**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Elevation of Privileges</td> </tr>
  <tr> <td>Description</td> <td>An adversary can gain unauthorized access to resources in Azure subscription. The adversary can be either a disgruntled internal user, or someone who has stolen the credentials of an Azure subscription.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable fine-grained access management to Azure Subscription using RBAC.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Design</td> </tr>
</table>

**24. An adversary may spoof an Azure administrator and gain access to Azure subscription portal**

<table>
  <tr> <td>State</td> <td>Needs Investigation</td> </tr>
  <tr> <td>Priority</td> <td>High</td> </tr>
  <tr> <td>Category</td> <td>Spoofing</td> </tr>
  <tr> <td>Description</td> <td>An adversary may spoof an Azure administrator and gain access to Azure subscription portal if the administrator's credentials are compromised.</td> </tr>
  <tr> <td>Possible Mitigation(s)</td> <td>Enable fine-grained access management to Azure Subscription using RBAC. Enable Azure Multi-Factor Authentication for Azure Administrators.</td> </tr>
  <tr> <td>SDL Phase</td> <td>Design</td> </tr>
</table>
