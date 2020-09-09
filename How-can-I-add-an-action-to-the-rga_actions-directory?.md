First off, start by creating your action as usual. Once it works you can simply move the file to the `$CHANSER/rga_actions` directory. You might need to change the namespace of your class from your user name to `chanser` in the header (.h) file for your class.

If you remove your class from your `$CHANSER_CLASSES` directory, make sure to remove it from the list of classes in `LoadMyClasses.C` to avoid an error message when using chanser_root. You may also get an error message stating `cling::DynamicLibraryManager::loadLibrary(): $CHANSER_CLASSES/YourAction_cpp.so: cannot open shared object file: No such file or directory.` which you can get rid of by removing other `.so` files from your `$CHANSER_CLASSES` directory.
 
You then need to include your class in the `RgaLinkDef.h` file like:

`#pragma link C++ class chanser::FiducialCutPCAL_uvw+;`

Finally, you need to edit the `CMakeLists.txt` file by adding your class (just after/before the previous class) to:

`ROOT_GENERATE_DICTIONARY(G__${CHANZER} FiducialCutPCAL_uvw.h LINKDEF RgaLinkDef.h)`

and

`add_library(${CHANZER} SHARED  FiducialCutPCAL_uvw.cpp  G__${CHANZER}.cxx)`

You can check that your code compiles and is linked correctly by rebuilding chanser. To push your changes to the github repository you need to be an approved collaborator. 

Please add instructions on how to use your action and its purpose in the `rga_actions/README.md` file. You should also add the recommended use of your action in the `$CHANSER/macros/RGA.C` file so that it can be easily loaded along with the other recommended RGA procedures.