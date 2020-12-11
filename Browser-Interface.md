
The sampler is configured using a single-page web application. To access, first join the sampler's Wifi network (SSID: eDNAnet, Password: biosampler) then open the URL http://192.168.10.1:8080

See [Wifi Access](https://github.com/sarahewebster/eDNA/wiki/Wifi-Access) for more details.

[[images/01-fullpage.png|alt=overview]]

## Set Parameters

Enter parameter values into the corresponding boxes (you can also adjust using the up/down arrows). A red X will appear beside any value that is out of range. A description of each parameter is available on a [separate page](eDNA-Input-and-Output#deployment-configuration).

[[images/05-parameter-check.png|alt=parameter entry]]

Select the check-box if you want to change the sample collection parameters.

[[images/10-collection-settings.png|alt=collection]]

## Start Deployment

After the parameters have been entered, click the "Start Deployment" button. When the *Deployment status* value changes to *active*, you can disconnect and deploy the sampler.

[[images/15-start.png|alt=starting]]

## Recovery

When the deployment is complete and the sampler recovered, reconnect to the web app to download the data-set archive file. If, for some reason, the deployment is still active after recovery, click the "Abort Deployment" button to stop it.

The archive format is described on a [separate Wiki page](eDNA-Input-and-Output#data-archive). Note that while all available data-sets are listed, the sample count is only displayed for the most recent 10. Clicking the "X" will delete the corresponding file.

[[images/20-complete.png|alt=complete]]
