## Shared Memory Programming with PThreads
A shared memory system is a system that uses multiple cores (or threads) that
all have access to the same memory locations.

Some things to consider are:
1. How to synchronize threads
1. Putting threads to sleep to wait for a condition
1. Critical sections
1. Acessing blocks of code to improve parallization
1. Negatives of using cache memory

Shared Memory programming can be implemented by using POSIX threads.


### Install Pthreads
Pthreads are available on most POSIX compliant Unix systems.


### Compiling and Running PThread Programs
To compile, run following command. Some systems automatically link the library
and `-lpthread` is not needed.
```
gcc -g -Wall -o program.out program.c -lpthread
```

To run
```
./program.out <args>
```

### Using Pthreads
To create a thread, we use the pthread.h API
```
int pthread_create(
    pthread_t*
    const pthread_attr_t*
    void*
```
## Shared Memory Programming with PThreads
A shared memory system is a system that uses multiple cores (or threads) that
all have access to the same memory locations.

Some things to consider are:
1. How to synchronize threads
1. Putting threads to sleep to wait for a condition
1. Critical sections
1. Acessing blocks of code to improve parallization
1. Negatives of using cache memory

Shared Memory programming can be implemented by using POSIX threads.


### Install Pthreads
Pthreads are available on most POSIX compliant Unix systems.


### Compiling and Running PThread Programs
To compile, run following command. Some systems automatically link the library
and `-lpthread` is not needed.
```
gcc -g -Wall -o program.out program.c -lpthread
```

To run
```
./program.out <args>
```

### Using Pthreads
To create a thread, we use the pthread.h API
```
int pthread_create(
    pthread_t*                thread_p                
    const pthread_attr_t*     attr_p
    void*                     (*start_routine)(void*)
    void*                     args_p
```


### Potential Problems with Shared Memory Programming

#### Global Variables
Global variables may cause a program to not have any errors if there is a
function that uses a local variable of the same name. If, for example, a
function changes the global variable when it intended to change the local
variable, this is a logical error, but this will not produce a compile or
runtime error.

In general, limit the number of global variables.


#### Critical Sections


### Potential Problems with Shared Memory Programming

#### Global Variables
Global variables may cause a program to not have any errors if there is a
function that uses a local variable of the same name. If, for example, a
function changes the global variable when it intended to change the local
variable, this is a logical error, but this will not produce a compile or
runtime error.

In general, limit the number of global variables.


#### Critical Sections
