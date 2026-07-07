---
topic: Linux
tags:
  - blog
  - linux
status: reviewed
created: 2026-07-06
---
# Goal

The Linux kernel mainly provides three major driver models: character devices, block devices, and network devices.

The goal of this blog is to document the first character device I implemented on Linux. I started learning Linux several weeks ago. Implementing my first character device has made me increasingly interested in Linux kernel development and  has helped me better understand the interaction between user space and kernel space. This blog walks through several steps that are beginner-friendly to build up a simple character device and the key takeaways that I got from this learning process.

# Character Device Architecture

**Overall workflow:**

user space program read/write/ioctl/close
-> VFS 
-> struct file 
-> file operations -> driver callback

open("/dev/name")
-> VFS
->  inode
-> major/minor
-> cdev
-> file -> f_op

The virtual file system (VFS) acts as the bridge between user applications and device drivers.

**There are five steps to learn how to develop a character device:**
- Step 1: module init and exit -- what happens when a module is loaded or unloaded
- Step 2: register device numbers -- identification numbers for devices, kernel needs these to know there are existing drivers and devices
- Step 3: cdev and file operations -- a structure to bind device number and file operations APIs
- Step 4: class and device -- expose the device to user space
- Step 5: device read and write -- the interaction between user space and kernel space

**When it comes to module file implementation, the source file's structure usually contains:**
- Header files: init, kernel, module, device, fs, cdev, uaccess.
- Global variables: dev_t, cdev, class, device, device buffer, fops and so on.
- File operation functions: device open, device close, device read, device write.
- Module init and exit functions: device init, device exit.
- Module license "GPL", author and description.

# Steps to Build a Character Device
## Module init and exit

These callbacks are executed when the module is loaded and unloaded. This process involves two vital functions `module_init()` and `module_exit()`, and two vital predefined compiler macros `__init` and `__exit`. Use the latter two macros when defining init and exit callback functions.

Initialization usually involves registering the device with the kernel and exposing it to user space, while cleanup contains unregister device and removing from class. Here is an simple example:

```c
#inlcude <linux/init.h>

static int __init dev_init(void){
	// Register the device num
	// Bind cdev with fops
	// Register cdev with device num
	// Create class
	// Create device instance
	return 0; // Init success.
}

static void __exit dev_exit(void){
	// Destroy device
	// Destroy class
	// Delete chardev
	// Unregister cdev with device number
}

module_init(dev_init);
module_exit(dev_exit);
```

## Register the device numbers

The device numbers serve as identification numbers for the existing drivers and devices, they let the kernel know their existence. Thus, before we start to create a device/driver instance, we need to register a number for them. There are usually two methods to apply for the device numbers, we can either create one with specific kernel unused major number, or ask the kernel to dynamically create one for us. We will use the latter one with `alloc_chardev_region()`.

Let's talk more about the implementation details. The most important one is `dev_t`, this is a data type that contains both the major and minor number. This introduces two more concepts: the major number, which usually represents a type of driver; while the minor number represents individual device instances. For example, we can have a chardev type, with many instances such as dev0, dev1. And `dev_t` is the combination of major number and minor number. We can use the following macros to operate on this data type: MAJOR(devnum), MINOR(devnum) and MKDEV(major, minor).

Aside from the data type, the following functions are used to register the device number and unregister them: `alloc_chrdev_region()` and `unregister_chrdev_region()`. The following is a simple example:

```c
#include <linux/device>

static dev_t devNum;
#define DEVICE_NAME "chardev"

static int __init dev_init(void){
	int ret;
	
	ret = alloc_chrdev_region(&devNum, 0, 1, DEVICE_NAME);
	if (ret < 0){
		// Report an error
	}
	
	return 0;
}

static void __exit dev_exit(void){
	unregister_chrdev_region(deNum, 1);
}
```

## `cdev` and `fops`

After registering the device number, the kernel knows that a character device exists, but it still does not know which driver callbacks should handle operations on that device. Thus, we will create chardev instances and associate them with the allocated device numbers. So, this introduces `cdev` and `fops`. These two are key data structures:
- `cdev` represents a character device inside the kernel. Include the header file `linux/cdev.h` to call it and its API functions properly.
- `file_operations` is used to describe file operation APIs. There are some often used ones: read, write, open, release, unlocked_ioctl.

To implement the character device in the kernel space, we need to bind the chardev with file operations through `cdev_init()` and register the character device with the allocated device number through `cdev_add()`.

Here is an simple application:
```c
#include <linux/device>
#include <linux/cdev>
#include <linux/fs>

static dev_t devNum;
#define DEVICE_NAME "chardev"
static struct cdev chardev;
static struct file_operations fops={
	.owner = THIS_MODULE,
	.open = dev_init,
	.release = dev_release,
	.read = dev_read,
	.write = dev_write,
};

static int __init dev_init(void){
	int ret;
	
	ret = alloc_chrdev_region(&devNum, 0, 1, DEVICE_NAME);
	if (ret < 0){
		// Report an error
	}
	
	cdev_init(&chardev,  &fops);
	chardev.owner = THIS_MODULE;
	
	ret = cdev_add(&chardev, deNum, 1);
	if (ret < 0){
		// Report an error
	}
	
	return 0;
}

static void __exit dev_exit(void){
	unregister_chrdev_region(deNum, 1);
	cdev_del(&chardev);
}
```

## `class` and `device`

After the device instance is created, it now exists in kernelspace, but the device is not yet accessible from user space. So now, we will expose it to userspace by creating a device node that becomes available under `/dev`. This introduces two concepts: `class` and `device`. We will then create the character device class, and then add specific instances under this class.

The key data structures and APIs:
```c
struct class* cls;
struct device* chardev;
#define CLASS_NAME "chardev_class"
#define DEVICE_NAME "chardev"

cls = class_create(CLASS_NAME);
class_destroy(cls);

chardev = device_create(cls, NULL, deviceNum, NULL, DEVICE_NAME);
device_destroy(cls, chardev);
```

From userspace, how to access them? As for the class, it is created under `/sys/class/chardev_class` and for device, it can be checked under `/dev/chardev`.

## `read` and `write`

These two play an important role in the data interaction between user space and kernel space. These two spaces are isolated from each other and kernel space is not allowed to access userspace data through pointers directly because invalid user pointers could crash the kernel. So the data transfer between userspace and kernel space is carefully controlled through `copy_from_user()` and `copy_to_user()`.

To make the workflow clearer:
```text
read():
kernel buffer
	|
copy_to_user()
	|
user buffer

write():
user buffer
	|
copy_from_user()
	|
kernel buffer
```

Here are the examples to implement `read()` and `write()`:
```c
#define BUFFER_SIZE 256

static size_t bufferLen;
static char deviceBuffer[BUFFER_SIZE];

static ssize_t dev_write(struct file* file,
                         const char __user *userbuf,
                         size_t len,
                         loff_t *offset){
	size_t bytes_to_write;
	bytes_to_write = min(len, (size_t)(BUFFER_SIZE - 1));
	if (copy_from_user(deviceBuffer, userbuf, bytes_to_write))
		return -EFAULT;

	deviceBuffer[bytes_to_write] = '\0';
	bufferLen = bytes_to_write;

	printk(KERN_INFO "chardev: received %zu bytes: %s\n", bytes_to_write, deviceBuffer);

	return bytes_to_write;
}

static ssize_t dev_read(struct file* file,
                        char __user *userbuf,
                        size_t len,
                        loff_t *offset){
	if (*offset >= bufferLen) return 0; // check EOF

	size_t bytes_to_read;
	bytes_to_read = min(len, bufferLen - (size_t)*offset);
	if (copy_to_user(userbuf, deviceBuffer + *offset, bytes_to_read))
		return -EFAULT;
	*offset += bytes_to_read;
	printk(KERN_INFO "chardev: sent %zu bytes\n", bytes_to_read);
	return bytes_to_read;
}
```

# Key Takeaways

### Character Device is Built Incrementally

Building a character device is an incremental process. When I first look at the example code, I knew nothing about these APIs and the order of implementing them. I felt like I will never learn how to write this code by myself. However, after figuring out the correct way to learn this, I found the implementation process started to make sense to me. All of these things became much more interesting me. By following the sequence I mentioned above, I was able to understand how these things connect with each other and how to reach the final step of creating a character device properly. Each stage in the implementation process has a unique responsibility and together they make the data flow between userspace and kernel space.

### Understanding the VFS Access Path

VFS plays an important role in decoupling applications from device drivers. Applications never call driver callbacks directly. Instead, system calls are first handled by the Virtual File System, which dispatches requests to the corresponding driver through `file_operations`. One interesting discovery during this learning process is that `open()` doesn't follow the same access path as the other file operations. When the kernel opens the device for the first time, it first accesses the `inode`, and thenlocates the corresponding  cdev, and finally obtains the associated file operations. During this process, the VFS initializes the struct file object. Subsequent operations such as `read()`, `write()`, and `ioctl()` access the driver through this `struct file`.

### Resource Lifetime Matters

One principle that appeared repeatedly throughout this project is that resources should be released in the reverse order of initialization. This makes sense to me as I am also learning C++ object lifecycle recently, and learned that when objects go out of scope, the release of local resources/variables also follow the reverse order of declaration; this analogy also helped me understand why character device resources are released in the reverse order of initialization.