##Introduction
This guide will take you through installing and running [Panoptes](https://github.com/zooniverse/Panoptes) on a small (~20 GB) Ubuntu-based Virtual Machine (VM). We have used a **Xubuntu 14.04** guest VM running on a Windows 7 [VirtualBox](https://www.virtualbox.org/) host (a typical configuration in schools).

_To setup your guest VM, please refer to this [CERN@school guide](https://github.com/CERNatschool/getting-started/wiki/Creating-a-Xubuntu-14.04-Virtual-Machine-with-VirtualBox)_.

##Software

###(J)Ruby management with RVM
Panoptes is powered by JRuby, a Java implementation of the Ruby programming language. Managing different versions of JRuby (and Ruby, for that matter) is made relatively simple with [RVM](https://rvm.io/). We recommend installing RVM following the instructions [here](https://rvm.io/rvm/install).

###Ruby
Install **Ruby 2.0.0 (patch 195)** by typing:

```bash
$ rvm install ruby-2.0.0-p195 -- --enable-shared
```

The <code>--enable-shared</code> option is required by the **rice** Ruby Gem, which is used by **Cellect** (see below). Create a new _GemSet_ for your Zooniverse work with:

```bash
$ rvm use ruby-2.0.0-p195@zooniverse --create
```

###JRuby
Panoptes has been tested against **JRuby 1.7.16**, and relies on some Ruby 2.0 features, so install it by typing:

```bash
$ rvm install jruby-1.7.16 --2.0
```

##Services

##The Panoptes Application

##Useful links

* [The Panoptes GitHub repository](https://github.com/zooniverse/Panoptes);
* [The CERN@school guide to setting up a VM](https://github.com/CERNatschool/getting-started/wiki/Creating-a-Xubuntu-14.04-Virtual-Machine-with-VirtualBox);
* [VirtualBox](https://www.virtualbox.org/);
* [The RVM homepage](https://rvm.io/);