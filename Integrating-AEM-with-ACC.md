The following steps are described in detail in this [document](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/campaignonpremise.html)

Helpful links: [Troubleshooting your Adobe Campaign Integration](https://experienceleague.adobe.com/docs/experience-manager-64/administering/integration/troubleshooting-campaignintegration.html?lang=en#:~:text=If%20Adobe%20Campaign%20displays%20an%20error%20when%20clicking%20the%20Synchronize%20button&text=To%20fix%20this%20issue%2C%20make,IP%2Daddress%20solved%20this%20issue.)

[Working with Adobe Campaign Classic and Adobe Campaign Standard](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/aem-adobe-campaign/campaign.html?lang=en)

Adobe Campaign lets you manage email delivery content and forms directly in Adobe Experience Manager.

To use both solutions together at the same, you must first configure them to connect to one another. This involves configuration steps in both Adobe Campaign and Adobe Experience Manager.

**Start off by Configuring Adobe Campaign:**
1. Log into the Adobe Campaign instance
2. Tools > Advanced > Import package 
3. Select the package type to install > Install a standard package 
4. Select AEM integration package from the list
5. Click Next, and then Start.

**Configure aemserver operator**
1. Log into the ACC
2. Select Explorer > Adminstration > Access Managment > Operators
3. Under aemserver Edit > Access rights > Edit access parameters
> By default, no security zone is configured for this operator. To connect to Adobe Campaign via AEM, you must select one.
> In the serverConf.xml file, the allowUserPassword attribute of the selected security zone must be set to true to authorize AEM to connect Adobe Campaign via login/password. 

**Configure an AEM external account**
1. Go to the Administration > Platform > External Accounts node.
2. Create a new external account and select the AEM type.
3.Enter the access parameters for your AEM authoring instance: the server address(make sure it does not end with a trailing slash) as well as the ID and password used to connect to this instance
4. Ensure the enabled checkbox is selected

**Verify the AEMResourceTypeFilter option**
1. Go to Platform > Options.
2. In the AEMResourceTypeFilter option, check that the paths are correct. This field must contain the value:
mcm/campaign/components/newsletter,mcm/campaign/components/campaign_newsletterpage,mcm/neolane/components/newsletter

Or in some cases, the value is as follows:
mcm/campaign/components/newsletter

> In serverConf.xml on the ACC instance the host on which the AEM is hosted needs to be whitelisted under <urlpermission> node

**Configure AEM**
1. From the authoring instance, select AEM logo> Tools > Deployment > Replication > Agents on author, then click Default Agent.
2. Click Edit then select the Transport tab
3. Configure the URI by replacing localhost with the IP address or the address of the AEM publishing instance.

**Connect AEM to ACC**
1. Connect to your AEM authoring instance.
2. Select Tools > Operations > Cloud Services > Legacy Cloud Services, then Configure now in the Adobe Campaign section.
3. Create a new configuration by entering a Title and click Create.
4. Edit the configuration so that it matches the parameters of your Adobe Campaign instance.
>     Username: aemserver, the Adobe Campaign AEM Integration package operator used to establish the link between the two solutions.
>     Password: Adobe Campaign aemserver operator password. You may have to re-specify the password for this operator directly in Adobe Campaign.
>     API End Point: Adobe Campaign instance URL.
5. Select Connect to Adobe Campaign and click OK.
(After you create your email and publish it, you need to re-publish the configuration onto your publish instance.)

**Configuring the externalizer**
Make sure you configure the externalizer server at https://host:port/system/console/configMgr/com.day.cq.commons.impl.ExternalizerImpl
Configure the domains with the correct host and port. (Avoid using localhost)

Follow this [document](https://experienceleague.adobe.com/docs/experience-manager-65/authoring/aem-adobe-campaign/campaign.html?lang=en) to create an email with AEM and process it with Adobe Campaign.

If Adobe Campaign displays an error when clicking the Synchronize button in Adobe Campaign Classic

> __Error while executing the method ‘aemListContent' of service [nms:delivery](https://nmsdelivery/)__
> __To fix this issue, make sure the AEM connection-url configured in the External Accounts is reachable from the machine.__
> __A switch from localhost to an IP-address solved this issue.__

