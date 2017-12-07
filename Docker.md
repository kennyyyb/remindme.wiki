# PROBLEM :: Docker not starting

## FIX :: 
Run `bcdedit /set hypervisorlaunchtype auto` from the command line as administrator. 

## MORE INFO ::
Error log files can be found in C:\Users\Admin\AppData\Local\Docker\log.txt

When investigating the error logs, the following was being reported : 

> Virtual machine 'MobyLinuxVM' could not be started because the hypervisor is not running.
>
>'MobyLinuxVM' failed to start. (Virtual machine ID B589E67B-AF2C-4077-B334-131708555663)
>
> Virtual machine 'MobyLinuxVM' could not be started because the hypervisor is not running (Virtual machine ID B589E67B-AF2C-4077-B334-131708555663).
>
> The following actions may help you resolve the problem:
>
> 1) Verify that the processor of the physical computer has a supported version of hardware-assisted virtualization.
> 
> 2) Verify that hardware-assisted virtualization and hardware-assisted data execution protection are enabled in the BIOS of the physical computer.  (If you edit the BIOS to enable either setting, you must turn off the power to the physical computer and then turn it back on.  Resetting the physical computer is not sufficient.)
>
> 3) If you have made changes to the Boot Configuration Data store, review these changes to ensure that the hypervisor is configured to launch automatically.

The issue in this case was item 3. 

## ADDITIONAL RELATED INFO ::

* Intel Processor Identification Utility (available as a download from intel) provides definitive information about Virtualization. 
* Hyper-V Manager program

## REFERENCE PAGES ::

https://superuser.com/questions/858259/hyper-v-reports-that-the-hypervisor-is-not-running-how-to-start-the-hypervisor

https://docs.docker.com/docker-for-windows/troubleshoot/#hyper-v


***
# PROBLEM :: `docker-compose up` gives IOError

`docker-compose up` gives a `IOError: [Errno 0] Error` when pulling elasticsearch and cerebro images. 

## REFERENCE PAGES ::

https://github.com/docker/compose/issues/5019