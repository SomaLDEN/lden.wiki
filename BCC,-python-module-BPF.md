##kprobes
-----
KProbes is a debugging mechanism for the Linux kernel which can also be used for monitoring events inside a production system
- Kprobe enalbes you to dynamically break into any kernel routine and collect debuggin and performance information non-disruptively.
- you can trap at almost any kernel code address(*), specifying a handler routine to be invoked when the breakpoint is hit
1. kprobe
	- A kprobe can be inserted on virtually any instruction in the kernel
2. jprobe
	- jprobe is inserted at the entry to a kernel funciton, and provides conveniet access to the function's arguments.
3. kertprobe
	- A return probe fires when a specified function returns.


##import modules
### from \_\_future\_\_ import print\_function
-----
make print function
### atexit
-----
The atexit module defines a single function to register cleanup functions. 
### from collections import MutableMapping
----
- collection module : this module implements specialized container datatypes provideing alternatives to Python's general purpose built-in containers, dic, list, set and tuple
- mutablemapping : inherit mapping, Acontainer object that supports arbitary key lookups and implements the methods specified in the mapping of MutableMapping abstract base classes.  mutable

### ctypes
-----
ctypes is a foreign function library for Python 
It provides C compatible data types, and allows calling functions in DLLs or shared libraries. It can be used to wrap these libraries in pure Python

### fcntl
----
This module performs file control and I/O conrtorl on file descriptors. It is an interface to the fcntl() and ioctl() Unix routines.

### json
----
json module
### os
----
This module provides a portable way of using operation system dependent functionality.

### from subprocess import Popen, PIPE
----
for subprocess , and IPC
### sys
---
this module provides access to some variables used or maintained by the interpreter and to functions that interact strongly with the interpreter. It is always available.

##code 
----
``` python
lib = ct.CLDD("libbcc.so")
```
load dynamic linking library

29 ~70 lines, keep in sync with bpf\_common.h
72~93 lines, keep in sync withlibbpf.h


##global variable
----
```python
open_kprobes = {}
tracefile = None
TRACEFS = "/sys/kernel/debug/tracing" #tracing files directory
KALLSYMS = "/proc/kallsyms" #kernel symbol
ksym_addrs = [] #kernel symbol address list
ksym_names = [] #kernel symbol name list
ksym_loaded = 0 #kernel symbol loaded count
stars_max = 38 #
```

##def
----
```python
@atexit.register
def cleanup_kprobes():
    for k, v in open_kprobes.items(): #key, value
        os.close(v) #close file discriptor(for kprobe)
        desc = "-:kprobes/%s" % k
        lib.bpf_detach_kprobe(desc.encode("ascii"))
    if tracefile:
        tracefile.close()
```

##Class BPF(object)
----
###attribute
----
```python
#ebpf program type?? need to check
SOCKET_FILTER = 1
KPROBE = 2
SCHED_CLS = 3
SCHED_ACT = 4

#map type
HASH = 1
ARRAY = 2
PROG_ARRAY = 3
```

###class Function(object)
-----
```python
	class Function(object):
        def __init__(self, bpf, name, fd):
            self.bpf = bpf
            self.name = name
            self.fd = fd
```

###class Table(MutableMapping)
------
#### \_\_init\_\_
```python
	def __init__(self, bpf, map_id, map_fd, keytype, leaftype):
            self.bpf = bpf #(BPF class)
            self.map_id = map_id #map_id
            self.map_fd = map_fd  #map_ file descrptor
            self.Key = keytype   #Key type
            self.Leaf = leaftype  #value type
            self.ttype = lib.bpf_table_type_id(self.bpf.module, self.map_id) #map type ex)HASH, ARRPY, PROG_ARRAY
```
####key\_sprintf(self, key)
-----
```
        def key_sprintf(self, key):
            key_p = ct.pointer(key)
            buf = ct.create_string_buffer(ct.sizeof(self.Key) * 8)
            res = lib.bpf_table_key_snprintf(self.bpf.module, self.map_id,
                    buf, len(buf), key_p)
            if res < 0:
                raise Exception("Could not printf key")
            return buf.value
```
return and print key in map by key
if does't exist key , raise error
####leaf\_sprintf(self, leaf):
----
return and print value(leaf) in map by value(leaf)
if does't exist leaf , raise error

####key\_scanf(self, key\_str)
-----
insert key\_string to map and return Key
or 
just scanf

####leaf\_scanf(self, leaf\_str)
----
insert leaf\_string to map and return leaf 

#### \_\_getitem\_\_(self, key)
-----
get leaf value from map using by key

#### \_\_setitem\_\_)self, key, leaf)
----
using bpf\_update\_elem()
update key value to map

#### clear(self)
---
clear all BPF TABLE

#### \_stars(val, val\_max, width)
----
for good looking


#### \_print\_log2\_hist(self, vla\_type="value")
print a table as a log2 histogram
the table must be stored as log2.
the type argument is optional, and is a column header.


#### iter(self)
return iterater

#### keys(self)
return iterater

#### class Iter in Table class
This class has methods fo iterator

#### next(self, key)
----
return next\_key

### \_find\_file(filename)

find file 

### \_\_init\_\_(self, src\_file\="", hdr\_file"", text=None, debug=0)
```text
Create a a new BPF module with the given source code.
        Note:
            All fields are marked as optional, but either `src_file` or `text`
            must be supplied, and not both.
        Args:
            src_file (Optional[str]): Path to a source file for the module
            hdr_file (Optional[str]): Path to a helper header file for the `src_file`
            text (Optional[str]): Contents of a source file for the module
            debug (Optional[int]): Flags used for debug prints, can be |'d together
                0x1: print LLVM IR to stderr
                0x2: print BPF bytecode to stderr
```

```
        self.debug = debug
        self.funcs = {} 
        self.tables = {}
        if text:#when user wirte code to parmeter
            self.module = lib.bpf_module_create_c_from_string(text.encode("ascii"), self.debug)
        else:
            src_file = BPF._find_file(src_file)
            hdr_file = BPF._find_file(hdr_file)
            if src_file.endswith(".b"):
                self.module = lib.bpf_module_create_b(src_file.encode("ascii"),
                        hdr_file.encode("ascii"), self.debug)
            else:
                self.module = lib.bpf_module_create_c(src_file.encode("ascii"),
                        self.debug)

        if self.module == None:
            raise Exception("Failed to compile BPF module %s" % src_file)

        # If any "kprobe__" prefixed functions were defined, they will be
        # loaded and attached here.
        self._trace_autoload()

```

### load\_funcs(self, prog\_type = KPORBE):
load all functions in this BPF module with the given type.
use def load\_func() method
return a list of the function handles.

### load\_func(self, func\_name, prog\_type):
return one Function class (with func name, fd)
and register that Function class to self.funcs  dictionary by func\_name, class Function(key, value)


### dump\_func(self, func\_name)
Return the eBPF bytecodes for the specified function as a string


type setting?
```python
str2ctype = {
        u"_Bool": ct.c_bool,
        u"char": ct.c_char,
        u"wchar_t": ct.c_wchar,
        u"char": ct.c_byte,
        u"unsigned char": ct.c_ubyte,
        u"short": ct.c_short,
        u"unsigned short": ct.c_ushort,
        u"int": ct.c_int,
        u"unsigned int": ct.c_uint,
        u"long": ct.c_long,
        u"unsigned long": ct.c_ulong,
        u"long long": ct.c_longlong,
        u"unsigned long long": ct.c_ulonglong,
        u"float": ct.c_float,
        u"double": ct.c_double,
        u"long double": ct.c_longdouble
    }
```

### \_decode\_table\_type(desc)
---
추가 필요
### \_get\_table(self, name, keytype=None, leaftype=None)
----
use Table name with keytype and leaftype , keytype and leaftype can be None
select that table
return BPF.Talbe class

```

    def __getitem__(self, key):
        if key not in self.tables:
            self.tables[key] = self.get_table(key)
        return self.tables[key]

    def __setitem__(self, key, leaf):
        self.tables[key] = leaf

    def __len__(self):
        return len(self.tables)

    def __delitem__(self, key):
        del self.tables[key]

    def __iter__(self):
        return self.tables.__iter__()
```


### attach\_raw\_socket(fn, dev) @staticmethod
----
attach bpf module to socket

### \_get\_kprobe\_functions(event\_re)
----
use **awk** 
print 1 field 
and maybe get TRACEFS (file) info 
and return line?

### attach\_kprobe(self, event="", fn\_name="", event\_re="",pid=0, cpu=-1, group\_fd=-1)
----
```python
    def attach_kprobe(self, event="", fn_name="", event_re="",
            pid=0, cpu=-1, group_fd=-1):

        # allow the caller to glob multiple functions together
        if event_re:
            for line in BPF._get_kprobe_functions(event_re):
                try:
                    self.attach_kprobe(event=line, fn_name=fn_name, pid=pid,
                            cpu=cpu, group_fd=group_fd)
                except:
                    pass
            return

        fn = self.load_func(fn_name, BPF.KPROBE)
        ev_name = "p_" + event.replace("+", "_").replace(".", "_")
        desc = "p:kprobes/%s %s" % (ev_name, event)
        res = lib.bpf_attach_kprobe(fn.fd, ev_name.encode("ascii"),
                desc.encode("ascii"), pid, cpu, group_fd)
        if res < 0:
            raise Exception("Failed to attach BPF to kprobe")
        open_kprobes[ev_name] = res
        return self
```
attach kprobe (in c library)
### detach\_kprobe(event)
-----
detach kprobe

###attach\_kretprobe
----
when module return

###detach\_kretprobe(event)
----
detach kretprobe

### \_trace\_autoload(self):
---
Cater to one-liner case where attach\_kprobe is omitted and C function
name matches that of the kprobe

###trace\_open(self, nonblocking=False)
Open the trace\_pipe if not already open

###trace\_fields(self, nonblocking=False)
Read from the kernel debug trace pipe and return a tuple of the
fields (task, pid, cpu, flags, timestamp, msg) or None if no
line was read (nonblocking=True)

###trace\_readline(self, nonblocking=False)
trace\_readline(nonblocking=False)
Read from the kernel debug trace pipe and return one line
If nonblocking is False, this will block until ctrl-C is pressed.

###trace\_print(self, fmt=None):
trace\_print(self, fmt=None)
Read from the kernel debug trace pipe and print on stdout.
If fmt is specified, apply as a format string to the output. See
trace\_fields for the members of the tuple
example: trace\_print(fmt="pid {1}, msg = {5}")
  