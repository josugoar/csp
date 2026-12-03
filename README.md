# csp

<p align="center">
  <img src="assets/csp.png" alt="csp" width="640" height="320" />
</p>

<h1></h1>

> ©️ 🧠 👉 Smart pointers for modern C

CSP (C Smart Pointers) is a C++ inspired smart pointer library for C23 (can be backported to C11, but wanted to check out the new features) specifically inspired by [Boost.SmartPtr](https://www.boost.org/doc/libs/1_82_0/libs/smart_ptr/doc/html/smart_ptr.html) and C++20 smart pointers from the [memory](https://en.cppreference.com/w/cpp/memory) header and the corresponding [libc++](https://github.com/llvm/llvm-project/tree/main/libcxx) implementation. It makes extensive use of modern C23 features such as `nullptr`, `constexpr`, attributes, unnamed arguments, `auto` type inference, empty initializers and `static_assert`, as well as C11 atomics and threads, so a C23 compiler is required to build it.

## Features

* **Strict ownership semantics** up to what the C language allows. This is to say that ownership modifying operations must be explicitly stated in code and force the programmer to make the right decisions. Thanks to the "pass by value" nature of csp smart pointers, it is not possible (in a conventional fashion) to mix up types when passing pointers around.

* **RAII** (Resource Acquisition Is Initialization), thanks to the use of GCC's cleanup attribute. This is mainly for convenience and to avoid having to call each object's "destructor" (or equivalent in C) manually. Inspired by its use in the [systemd](https://news.ycombinator.com/item?id=11305142) codebase. Avoid unless specifically using [GNUC](https://gcc.gnu.org/onlinedocs/gcc/C-Extensions.html) *-std=gnu** instead of plain C. Also, having defined the API, it is possible to use a custom static analyzer to check whether smart pointer destructors are called, which would "entirely" solve the memory allocation problem while defining strict ownership semantics.

* A **similar interface to C++** smart pointers, with the exception of having to acquire the pointer from the smart pointer using the `get` function to manipulate it. This is due to the lack of operator overloading in C. Aside from that, it follows the standard "object oriented" interface commonly used in C libraries that is similar to the `init` and `destroy` functions originally present in posix, the C standard library and others, except that constructors return a copy due to the inexpensive nature of smart pointers (this allows for a **very** succinct calling style).

* **Thread safe** reference counting, using C11 atomics and threads. Non local shared pointers make use of atomic operations to ensure thread safety and employ some of the optimizations present in libc++, although not extensive.

* **Atomic** specializations of shared pointers. Shared pointers themselves are not atomic by default, but their reference counters are, which can cause data races if accessed concurrently. Atomic shared pointers are useful for when the shared pointer itself needs to be accessed concurrently, but they are implemented using mutexes, which are slower than intrinsic atomic operations, due to the (very heavily) increased complexity of pure atomics. They even have modern wait/notify support!

* **Generic** pointers thanks to the use of `void *`. This allows the use of any type of pointer for storage, not including function pointers (technically undefined behavior because of no guarantees of both sharing the same size). This approach, however, limits type safety, and while it is possible to use macro and `_Generic` magic to dispatch to the correct function depending on the number and type of the arguments at compile type, or generate the entire code from macros or use gnuc macro extensions, it gets messy extremely quickly and `void *` is usually the preferred solution, even by the standard.

* ~~Boost.SmartPtr **extended smart pointers** in the form of pointer types not present in the C++ standard library. They don't matter a whole lot in C++ because of weird class member packing optimizations with templates, but since C cannot do such things, they are useful to have as little (to practically none) overhead as possible.~~

  * This would require splitting the API into multiple similarly flavoured pointer types (eg. local, nonlocal) and would kill generalizability.

* Implements common **optimizations** found in libc++ and Boost.SmartPtr, as well as the usual single allocations for the control block and the object itself using `csp_make_*` and `csp_allocate_*` type functions.

* **Error handling** is achieved through out error pointers to preserve return values and allow for a very terse syntax which allows for straight forward ownership semantics. Similar to [GLib](https://docs.gtk.org/glib/error-reporting.html) error reporting approach without the *absolutely crazy* decision of aborting the program on insufficient memory.

## Possible improvements

* ~~Custom allocation support. This is very easy to implement but would require and additional overhead of at least one function pointer in each control block of shared pointers, since it is not possible to explicitelly do [EBO](https://en.cppreference.com/w/cpp/language/ebo) (Empty Base class Optimization) and it would require to add the corresponding allocation and deallocation functions inside it. CSP smart pointers already have an overhead of one function pointer when using the default deleter, which is minuscule in comparison to other "generic" solutions that always require memory allocation.~~

    * Since the overhead is negligible while the benefits are immense, like being able to use smart pointers on some freestanding libc implementations that don't have malloc (even though now it seem to be required anyway), it is now implemented.

* ~~C++20 `wait`/`notify` atomic functions. They are not trivial to implement and are hard to test, so they are not a priority at the moment.~~

    * `wait`/`notify` is supported but the implementation does not use condition variables because of the overhead, instead, it uses a thread polling with timed backoff algorithm, so it's not atomic unfortunately.

* Lock-free atomic pointer specializations. Harder to implement. See [Inside STL: The atomic shared_ptr](https://devblogs.microsoft.com/oldnewthing/20241219-00/?p=110663).

## Example

```c
#include <csp.h>
#include <stdlib.h>
#ifdef __STDC_DEFER_TS25755__
#include <stddefer.h>
#endif

struct foo
{
    int *bar;
};

void foo_destroy(struct foo *p);

void consume_unique_ptr(csp_unique_ptr u);

void consume_shared_ptr(csp_shared_ptr s);

int main(void)
{
    /*
     * Manual csp_unique_ptr management.
     * A unique_ptr with a custom deleter is created, moved and destroyed.
     */
    {
        struct foo *p = (struct foo *)malloc(sizeof(*p));
        if (!p)
        {
            return;
        }

        csp_unique_ptr u = csp_unique_ptr_init_pd(p, foo_destroy);

        p = (struct foo *)csp_unique_ptr_get(&u);
        p->bar = nullptr;

        // Move ownership out of u, leaving it empty
        consume_unique_ptr(csp_unique_ptr_init_move_u(&u));

        // Safe to call even if u was already moved
        csp_unique_ptr_destroy(&u);
    }

    /*
     * Automatic RAII-style csp_unique_ptr management with the cleanup attribute.
     * The compiler destroys the unique_ptr at the end of the scope.
     */
#if __has_c_attribute(gnu::cleanup)
    {
        struct foo *p = (struct foo *)malloc(sizeof(*p));
        if (!p)
        {
            return;
        }

        csp_unique_ptr_cleanup u = csp_unique_ptr_init_pd(p, foo_destroy);

        p = (struct foo *)csp_unique_ptr_get(&u);
        p->bar = nullptr;

        consume_unique_ptr(csp_unique_ptr_init_move_u(&u));
    }
#endif

    /*
     * Automatic csp_unique_ptr management with C2Y TS 25755 defer.
     * Defer runs csp_unique_ptr_destroy at the end of the scope.
     */
#ifdef __STDC_DEFER_TS25755__
    {
        struct foo *p = (struct foo *)malloc(sizeof(*p));
        if (!p)
        {
            return;
        }

        csp_unique_ptr u = csp_unique_ptr_init_pd(p, foo_destroy);
        defer csp_unique_ptr_destroy(&u);

        p = (struct foo *)csp_unique_ptr_get(&u);
        p->bar = nullptr;

        consume_unique_ptr(csp_unique_ptr_init_move_u(&u));
    }
#endif

    /*
     * Shared pointer created with csp_make_shared and moved into a function.
     * Both the control block and the object are allocated together.
     */
    {
        auto e = (csp_exception)CSP_SUCCESS;

        int p = 1;

        auto s = csp_make_shared(sizeof(int), &p, &e);
        if (e != CSP_SUCCESS)
        {
            return;
        }

        // Move s ownership without changing the reference count
        consume_shared_ptr(csp_shared_ptr_init_move_s(&s));

        csp_shared_ptr_destroy(&s);
    }

    /*
     * Uninitialized shared pointer created with csp_make_shared_for_overwrite.
     * The value is written directly and a copy that shares ownership is returned.
     */
    {
        auto e = (csp_exception)CSP_SUCCESS;

        auto s = csp_make_shared_for_overwrite(sizeof(int), &e);
        if (e != CSP_SUCCESS)
        {
            return;
        }

        *(int *)csp_shared_ptr_get(&s) = 1;

        // Copy s to share ownership and increment the reference count
        consume_shared_ptr(csp_shared_ptr_init_copy_s(&s));

        csp_shared_ptr_destroy(&s);
    }
}

void foo_destroy(struct foo *p)
{
    free(p->bar);
    free(p);
}

void consume_unique_ptr(csp_unique_ptr u)
{
    csp_unique_ptr_destroy(&u);
}

void consume_shared_ptr(csp_shared_ptr s)
{
    csp_shared_ptr_destroy(&s);
}
```

## Building

```sh
# Clone the repository
git clone https://github.com/josugoar/csp.git

# Enter the repository
cd csp

# Build Doxygen documentation
doxygen Doxyfile

# Create a build directory
mkdir build

# Enter the build directory
cd build

# Configure the build
cmake ..

# Build the library
cmake --build .

# Run the tests
ctest

# Install the library
cmake --install .

# Or run CPack to generate the installers
# for .tar.gz, .sh or .tar.z generators
cpack -C CPackConfig.cmake
```

## Acknowledgements

* The brief documentation is "adapted" (copied) from [cppreference](https://en.cppreference.com/w/).

* Some of the reference counting code was inspired mostly by [libc++](https://github.com/llvm/llvm-project/tree/main/libcxx) and also [MSVC](https://github.com/microsoft/STL) and [libstdc++](https://github.com/gcc-mirror/gcc/tree/master/libstdc%2B%2B-v3). It was interesting seeing the different but similar approaches to the same problem.
