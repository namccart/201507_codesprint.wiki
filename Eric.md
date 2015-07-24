## Dynamic Registration HOWTO:
* the dynamic libraries in your Android prefix (a.k.a. GRAND_SYSROOT) need to be updated according to the script rename_libs_for_dyn_registration.sh  (in the dynamic_registration branch of the grand_sysroot_tools repo on tiny)

## TODOs:
### grand_central dynamic registration:
* compiled Albert's dlopen()/dlsym() executable (dlfcn.h) for Android.  Executed at android shell to verify that functions were implemented.  Success!

### flowgraph_base rework:
* remove pmt init dict
* take a hier block instead of having an init_process() function
* figure out how to make boost::program_opts work with hier block arguments