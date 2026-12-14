

## FusionReactor Agent

The FusionReactor Agent monitors Java and ColdFusion. It provides real-time and historical data on web transactions, memory and CPU usage, database query performance, code details like memory and thread profiling, garbage collection data, automated error detection, and more.

Current version: 2026.2.1 - 10 December 2026

!!! info "Learn more" 
    [Release notes](/Latest-updates/release-notes/) <br>
    [MD5](https://docs.fusionreactor.io/Monitor-your-data/FR-Agent/Installation/md5/)

 
### Automatic    

Installing the **FusionReactor Administration Manager** using the automatic installer is a simple process that starts with the download page. <br>

<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/930599280?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="Quick and Easy Installation of FusionReactor Administration Manager (FRAM) on Windows"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script> 

**Step 1**: Install FRAM


| Full installer | 
|  :---:  |
| [Windows](https://download.fusionreactor.io/FR/Latest/FusionReactor_windows-x64.exe) |
| [Linux](https://download.fusionreactor.io/FR/Latest/FusionReactor_linux-x64.sh)  |
| [MacOS](https://download.fusionreactor.io/FR/Latest/FusionReactor_macos.dmg) | <br>

!!! info "Learn more"
    [Automatic installer](https://docs.fusionreactor.io/Monitor-your-data/FR-Agent/Installation/Automatic/)

**Step 2**: Install a FusionReactor instance using FRAM <br>

After successfully installing FRAM and activating your license key, the subsequent step involves installing FusionReactor onto a server.

<div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/928407289?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture; clipboard-write" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="How to install a FusionReactor instance using FRAM"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>

**Step 3**: Monitor your infrastructure with Grafana Alloy (optional)

To monitor your wider infrastructure - hosts, containers, databases, and cloud services - alongside your Java and ColdFusion applications, OpsPilot uses [Grafana Alloy](/Monitor-your-data/Infrastructure-monitoring/overview/), a lightweight, vendor-neutral collector.   <br>

!!! info "Learn more"
    [Infrastructure Monitoring with Grafana Alloy](/Monitor-your-data/Infrastructure-monitoring/overview/)
    

### Manual 

Manually installing FusionReactor requires you to directly place the FusionReactor installation files and configure the JVM arguments on your application servers. 

<div style="padding:55.83% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/465101100?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="FusionReactor Java APM - Manual Install for Tomcat on Windows Server 2016"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>

**Step 1**: Create a directory structure for FusionReactor and download the files:

[FusionReactor JAR](https://download.fusionreactor.io/FR/Latest/fusionreactor.jar)<br>
[Debugger Native Library](https://download.fusionreactor.io/FR/Latest/debuglibs.zip)

**Step 2**: Stop your application server

**Step 3**: Add additional JVM arguments to your application server configuration <br>

* Add a Java agent path (-javaagent argument) pointing to the fusionreactor.jar file.

* The Debug native library path (-agentpath argument) needs to be pointing to the debug library.

**Step 4**: Restart your application server


### Docker 
??? info "View more"

    <div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/465103334?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="Installing FusionReactor in Docker - Java Example"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>
    
    **Step 1**: Start with your base image

    ```
    FROM {your image}
    ```
    **Step 2**: Create a FusionReactor directory in the `/opt` directory

    ```
    RUN mkdir -p /opt/fusionreactor/instance/{your instance name}
    ```
    **Step 3**: Add the `fusionreactor.jar` file to the FusionReactor instance directory

    ```
    ADD https://download.fusionreactor.io/FR/Latest/fusionreactor.jar /opt/fusionreactor/instance/{your instance name}

    ```

    **Step 4**: Add the debug library file (`libfrjvmti_x64.so`) to the FusionReactor instance directory

    ```
    ADD https://download.fusionreactor.io/FR/Latest/libfrjvmti_x64.so /opt/fusionreactor/instance/{your instance name}
    ```

    **Step 5**: Set the `JAVA_OPTS` environment variable to include FusionReactor in the JVM arguments

    ```
    ENV JAVA_OPTS="-javaagent:/opt/fusionreactor/instance/{your instance name}/fusionreactor.jar=name=tomcat,address=8088 -agentpath:/opt/fusionreactor/instance/{your instance name}/libfrjvmti_x64.so"
    ```
     **Step 6**: Build your Docker image

    Your Dockerfile should now be set up to create a Docker image with FusionReactor integrated into your chosen instance. Make sure to replace {your image} with the actual base image you intend to use and {your instance name} with your instance (eg. Tomcat) and look at our [fusionreactor-docker](https://github.com/intergral/fusionreactor-docker) GitHub repository for other example Dockerfiles.
   

    
    <br>

    !!! info "Learn more"
        [Infrastructure Monitoring with Grafana Alloy](/Monitor-your-data/Infrastructure-monitoring/overview/)




### CommandBox

??? info "View more"

    To install FusionReactor in your CommandBox, we recommend using the [commandbox-fusionreactor module](https://www.forgebox.io/view/commandbox-fusionreactor). <br>

    
    <div style="padding:56.25% 0 0 0;position:relative;"><iframe src="https://player.vimeo.com/video/465103258?badge=0&amp;autopause=0&amp;player_id=0&amp;app_id=58479" frameborder="0" allow="autoplay; fullscreen; picture-in-picture" style="position:absolute;top:0;left:0;width:100%;height:100%;" title="Installing FusionReactor in CommandBox"></iframe></div><script src="https://player.vimeo.com/api/player.js"></script>

    **Step 1**: Install the commandbox-fusionreactor module

    ```bash
    CommandBox> install commandbox-fusionreactor
    ```


    **Step 2**: Register your FusionReactor license

    ```bash
     CommandBox> fusionreactor register XXXXX-XXXXX-XXXXX-XXXXX-XXXXX
    ```
    
    **Step 3 (optional)**: Use the following command to access the FusionReactor web admin
    
    ```bash
    CommandBox> fusionreactor open
    ```


    <br>


    <br>
    !!! info "Learn more"
        [Install in CommandBox](https://docs.fusionreactor.io/Monitor-your-data/FR-Agent/Installation/CommandBox/)
 




### Legacy versions

??? info "View more"

    It is possible to download previous versions of the FusionReactor Agent.


    !!! info
        [Download legacy versions](https://docs.fusionreactor.io/Monitor-your-data/FR-Agent/Installation/Download-Links/#downloading-legacy-versions)


---

## Infrastructure Monitoring with Grafana Alloy

To monitor your wider infrastructure - hosts, containers, databases, and cloud services - alongside your Java and ColdFusion applications, OpsPilot uses **Grafana Alloy**: a lightweight, vendor-neutral collector that gathers metrics, logs, and traces and ships them to OpsPilot through a single agent. It runs on Linux, Windows, macOS, Kubernetes, and Docker.

!!! info "Learn more"
    [Infrastructure Monitoring overview](/Monitor-your-data/Infrastructure-monitoring/overview/) <br>
    [Grafana Alloy shipping guide](/Monitor-your-data/OpenTelemetry/Shipping/Grafana-agent/)


---

## Kubernetes


**Step 1**: Download files from our [GitHub repo](https://github.com/intergral/fr-cloud-kps)

- `fr-cloud-kps-values.yaml`

- `fr-cloud-kps-authentication-secret.yaml`

**Step 2**: Customize the two files for installation

- `fr-cloud-kps-values.yaml`

Change `CLUSTER_NAME` to your Kubernetes cluster name.

- `fr-cloud-authentication-secret.yaml`

Change `PASSWORD` to your OpsPilot API key. 

**Step 3**: Run the following commands to create a new namespace to hold & deploy stack 

``` bash
kubectl create namespace kube-prometheus-stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl apply -n kube-prometheus-stack -f fr-cloud-kps-authentication-secret.yaml
helm upgrade --install -n kube-prometheus-stack -f fr-cloud-kps-values.yaml kube-prometheus-stack prometheus-community/kube-prometheus-stack --version 52.0.1
```

!!! info "Learn more"
    [Shipping K8s to FR](/Monitor-your-data/Kubernetes-monitoring/Shipping/)

