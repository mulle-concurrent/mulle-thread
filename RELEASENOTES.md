### 4.11.1


* Dependency libraries are no longer resolved outside the link phase, avoiding spurious `"MULLE__FOO__LIBRARY` was not found" configure failures in parallel multi-phase crafts
* Header-only (INTERFACE) libraries now clear `LIBRARY_COMPILE_TARGET` and `LIBRARY_LINK_TARGET,` letting callers detect them and skip `target_*()` personalization that would otherwise fail



* cover both mulle-thread.h and mulle-atomic.h with verbatim signatures, backend selection rules (C11 / pthreads / Windows) and the `0`-on-success convention
* document all once-init variants, the DATA/BUSY/DONE protocol, the recursive once, and the mutex/recursive-mutex scoped macros including their `return` pitfalls
* spell out the normalized signatures that differ from pthreads `(`mulle_thread_create`` handle last, ``mulle_thread_join`` returns the value cannnot be, TSS callback by value vs. pointer)
* expand the atomics section with CAS/weak-CAS naming, ordering guarantees, the intended ``intptr_t`` vs. pointer distinction, and the memory barrier's role in the once publish protocol
* add guidance on TSS destructors, ``MULLE_THREAD_CALL`,` ``MULLE_THREAD_USE_PTHREADS`` for sanitizer builds, and reference-counting via ``mulle_atomic_pointer_t``
* fix the once-init example to use ``mulle_thread_once_call`` with user data



* Point the install instructions at the current mulle-sde documentation site

## 4.11.0


* cover both mulle-thread.h and mulle-atomic.h with verbatim signatures, backend selection rules (C11 / pthreads / Windows) and the `0`-on-success convention
* document all once-init variants, the DATA/BUSY/DONE protocol, the recursive once, and the mutex/recursive-mutex scoped macros including their `return` pitfalls
* spell out the normalized signatures that differ from pthreads `(`mulle_thread_create`` handle last, ``mulle_thread_join`` returns the value cannnot be, TSS callback by value vs. pointer)
* expand the atomics section with CAS/weak-CAS naming, ordering guarantees, the intended ``intptr_t`` vs. pointer distinction, and the memory barrier's role in the once publish protocol
* add guidance on TSS destructors, ``MULLE_THREAD_CALL`,` ``MULLE_THREAD_USE_PTHREADS`` for sanitizer builds, and reference-counting via ``mulle_atomic_pointer_t``
* fix the once-init example to use ``mulle_thread_once_call`` with user data



* Point the install instructions at the current mulle-sde documentation site


## 4.10.0








* atomic pointer/functionpointer operations now default to ``seq_cst`` ordering instead of `relaxed`, fixing lost-update and stale-read bugs on weakly-ordered CPUs (ARM, PPC)
* ``mulle_atomic_memory_barrier`` is now a real thread fence, fixing publication of once-init data on non-TSO architectures
* new explicit ``_relaxed`/`_acquire`` variants for load, store, CAS and arithmetic so opt-in relaxed semantics remain available
* non-blocking once variants `(`mulle_thread_once_noblock`,` ``mulle_thread_once_do_noblock`,` ``*_call_noblock`)` now publish `DONE` after init, so mixing them with blocking once on the same flag can no longer hang
* add ``mulle_thread_equal()`` to compare thread handles portably
* add ``MULLE_THREAD_CALL`` calling-convention macro for portable thread entry functions (32-bit x86 Windows ``__stdcall`)`
* Windows: joined threads no longer leak their kernel handle
* Windows: mutex re-lock from the owning thread now self-deadlocks like the pthreads backend instead of silently succeeding
* pthreads backend now returns `0`/`-1` consistently instead of leaking `errno` values



* added Documentation & Guides section to README with API and coder guide links
* unified license header format across all source files with consistent copyright attribution


## 4.9.0





*  added (code moved from MulleObjC)
