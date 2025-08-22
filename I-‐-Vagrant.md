# Introduction

Vagrant is a tool for building complete development environments. It can be considered as a wrapper around virtualization technologies like VirtualBox, VMware, and others, providing a simple command-line interface and configuration files to manage the lifecycle of development environments. It allows developers to create, configure, and provision virtual machines easily, ensuring that the development environment is consistent across different systems.

_Vagrant is a HashiCorp tool that simplifies creating and managing developer environments. It bridges the gap between the host machine (your local computer) and the guest machine (the virtual environment) to ensure seamless integration._ [Official Documentation of Vagrant](https://developer.hashicorp.com/vagrant/tutorials/get-started/development-environment)

![vagrant usage](assets/vagrant.png)

# 1 - Important Notions

Some notions need to be clarified when working with Vagrant.

## 1.1 - Development environments with Vagrant

Development environments provide consistent setups for writing, testing, and debugging code. They help teams collaborate more effectively by ensuring reliability and portability, while addressing challenges like configuration drift and dependency issues.

## 1.2 - The Vagrant workflow

The standard Vagrant workflow includes:
  1. **Scope** - Identify the requirements for your development environment, such as the OS, tools, and dependencies.
  2. **Author** - Write the ` Vagrantfile` to specify your environment.
  3. **Manage** - Use Vagrant commands to start, stop, and destroy environments.
  4. **Share** - Distribute the Vagrantfile or a packaged box with your team for consistent setups.

By following this workflow, teams can quickly reproduce environments, reduce onboarding time, and minimize "**_works on my machine_**" issues (in the Vagrant Documentation it says really that). Vagrant's automation and versioning capabilities make it easy to maintain and update environments as project requirements evolve.

## 1.3 - Provisioning

Provisioning is the process of configuring and setting up the software and services within a Vagrant environment. Vagrant supports various provisioning methods, including **shell scripts**, **Ansible**, **Chef**, and **Puppet**. This allows developers to automate the setup of their development environments and ensure consistency across different machines. For simple, **provisioning** is typically done using shell scripts, which can be easily integrated into the Vagrant workflow.

## 1.4 - Provider

A provider is a plugin that Vagrant uses to manage different virtualization technologies. Providers are responsible for creating, configuring, and managing the virtual machines. Some popular providers include **VirtualBox**, **VMware**, **HyperV**, **libvirt**, etc... It's free to you to choose the provider that best fits your needs and infrastructure. Vagrant has good documentation for **VirtualBox**, **VMware**, and **HyperV**, not **`libvirt`**, and we'll see how to use it with Vagrant.

## 1.5 - Vagrant Box

A Vagrant box is a pre-configured virtual machine image that serves as a base for creating new Vagrant environments. Boxes can be shared and reused, allowing teams to standardize their development environments easily. Vagrant provides a public repository of boxes, and users can also create and publish their own. It can be compared to a template or blueprint for virtual machines, streamlining the process of setting up new environments, like a **docker image** we pull from a registry like Docker Hub, so here we pull a **box** the registry from the **Vagrant Cloud**.

## 1.6 - `Vagrantfile`

The `Vagrantfile` is a configuration file used by Vagrant to define the properties of the virtual environment. It specifies the base box to use, network settings, synced folders, and provisioning scripts. This file is written in Ruby and allows for a high degree of customization.

_Example of a `Vagrantfile`_:

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"
  config.vm.network "private_network", ip: "192.168.33.10"
  config.vm.synced_folder ".", "/vagrant", type: "rsync"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
  end

  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    apt-get install -y git
  SHELL
end
```

[**Official Vagrant Documentation - Vagrantfile**](https://developer.hashicorp.com/vagrant/docs/vagrantfile)

# 2 - `libvirt`

We only see `libvirt` here because it's the provider I use for this project. We will see another terms like `KVM` and `QEMU` and you will understand their relationship with `libvirt`.

## 2.1 - What is `libvirt`?

`libvirt` is an open-source API, daemon, and management tool for managing platform virtualization technologies. It provides a consistent interface for interacting with different hypervisors like KVM, QEMU, and others. `libvirt` simplifies the management of virtual machines, networks, and storage by providing a unified set of commands and tools.

## 2.2 - What is `KVM` ?

`KVM` (`K`ernel-based `V`irtual `M`achine) is a Linux kernel module that allows the kernel to function as a hypervisor. It enables the creation and management of virtual machines on Linux systems by leveraging the hardware virtualization features of modern processors. `KVM` provides a high-performance virtualization solution and is widely used in cloud computing and data center environments.

## 2.3 - What is `QEMU` ?

`QEMU` (`Q`uick `EMU`lator) is an open-source machine emulator and virtualizer. It allows users to run multiple operating systems on a host machine by emulating the hardware of the guest systems. `QEMU` can be used in conjunction with `KVM` to provide a complete virtualization solution, leveraging `KVM`'s hardware acceleration capabilities for improved performance. [**Official Documentation of QEMU**](https://www.qemu.org/documentation/).

### _What is the relationship between `libvirt`, `KVM`, and `QEMU`?_

`libvirt` acts as a management layer that interacts with various hypervisors, including `KVM` and `QEMU`. While `KVM` provides the underlying virtualization capabilities, `QEMU` offers the emulation of hardware devices. `libvirt` allows users to manage both `KVM` and `QEMU` instances through a unified API, simplifying the process of creating and managing virtual machines.

**`QEMU`** = machine (hardware) emulator.<br />
**`KVM`** = kernel module for Linux to enable virtualization; this is the hypervisor. QEMU can run without KVM but it can be quite a bit slower.<br />
**`libvirt`** = virtualization library which wraps QEMU and KVM to provide APIs for use by other programs, such as Vagrant, which is a tool for creating virtualized development environments

<u>**Vagrant uses `libvirt`, and `libvirt` uses `QEMU` and `KVM`.**</u>

## 2.4 - `virsh`

`virsh` is a command-line interface for managing virtual machines in a hypervisor environment, such as `KVM` (Kernel-based Virtual Machine). It allows users to create, start, stop, and manage virtual machines and their resources. We use `libvirt` as provider for this project, so all the emulated VMs (with QEMU, etc...) will be managed through `virsh`

I personally chose `libvirt` as provider because it's native to most Linux Distribution instead of Virtual Box for exemple. But it requires more configuration compared to other providers. We need to install the plugin `vagrant-libvirt`, here the [**Official Documentation of `vagrant-libvirt`**](https://vagrant-libvirt.github.io/vagrant-libvirt/), it provide a guide for install this plugin to Vagrant.

# Pretty cool useful commands to know

## Vagrant commands

- `vagrant init generic/fedora28 --box-version 4.3.12`: Initializes a new Vagrant environment with the specified box and version.
  - `vagrant`: command-line tool for managing Vagrant environments.
  - `init`: command to create a new Vagrantfile.
  - `generic/fedora28`: the name of the base box to use.
  - `--box-version 4.3.12`: specifies the version of the box to use.
- `vagrant up`: Starts the Vagrant environment and provisions the virtual machine.
- `vagrant halt`: Stops the running Vagrant environment.
- `vagrant provision`: Applies any changes made to the Vagrantfile or provisioning scripts.
- `vagrant reload`: Restarts the Vagrant environment, applying any changes made to the Vagrantfile.
- `vagrant destroy`: Destroys the Vagrant environment, removing all traces of the virtual machine.
- `vagrant box`: Manages Vagrant boxes (add, remove, list).
- `vagrant ssh`: Connects to the running Vagrant environment via SSH.
> You can add the flag `-c`/`--command` following by a command `"[SHELL_CMD]"` to run a specific command on the remote machine.

## `virsh` commands

- `virsh list`: Lists all active virtual machines.
- `virsh list --all`: Lists all virtual machines, including those that are not running.
- `virsh net-list`: Lists all virtual networks.
- `virsh start <vm-name>`: Starts a stopped virtual machine.
- `virsh shutdown <vm-name>`: Gracefully shuts down a running virtual machine.
- `virsh destroy <vm-name>`: Forces a virtual machine to stop.
- `virsh undefine <vm-name>`: Removes the definition of a virtual machine, but does not delete its disk images.
- `virsh console <vm-name>`: Connects to the console of a running virtual machine.

We use the `qemu:///system` URI to connect to the QEMU hypervisor, here some command to list VMs in this environment (and NOT with the `qemu:///session` URI, the [**Official Documentation of `libvirt` - Networks**](https://vagrant-libvirt.github.io/vagrant-libvirt/configuration.html#networks) says that).

In the Vagrantfile, you need to specify which URI to use for the libvirt connection, here the `qemu:///system` URI. The documentation says to explicitly disable the `qemu:///session` URI, passed to the `config.vm.provider` block.
```rb
    libvirt.qemu_use_session = false
  end
```

> With this line, a sudo request appears to use this URI each times you `vagrant up`, for avoid that, add yourself to the `libvirt` group:
```bash
sudo usermod -a -G libvirt $(USER)
```

So, every time you need to check your VM and virtual networks status with `virsh`, passed the flag `--connect` with the argument `qemu:///system`:
- `virsh --connect qemu:///system list --all`: Lists all virtual machines managed by the QEMU hypervisor.
- `virsh --connect qemu:///system net-list --all`: Lists all virtual networks managed by the QEMU hypervisor.

For **DESTROY** and **UNDEFINE** the entire definition of a virtual machine, you can use the following command:
```sh
virsh --connect qemu:///system destroy <vm-name>
virsh --connect qemu:///system undefine --domain <vm-name> --remove-all-storage
```

Same for virtual networks:
```bash
virsh --connect qemu:///system net-destroy <network-name>
virsh --connect qemu:///system net-undefine <network-name>
```

---

The next chapter will threat about **Kubernetes** and all its importants notions and components, **K3s**, and others things about **container orchestration**.
