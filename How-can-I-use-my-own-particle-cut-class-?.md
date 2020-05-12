When using your own classes they should be put in a directory which is linked to via the enviroment variable $CHANSER_CLASSES . Make sure this variable is set before using the skeleton class maker.

Use chanser_skeleton to make template class code, this code will inherit from BaseCut,

      chanser_skeleton CreateClassParticleCuts.C name=MyParticleCut

(Please choose something more meaningful than MyParticleCut, this is just for example.)

The class .h and .cpp files should now be in $CHANSER_CLASSES

      ls $CHANSER_CLASSES
      LoadMyClasses.C  MyParticleCut.cpp  MyParticleCut.h

The file LoadMyClasses.C is generated automatically the first time you make a class. And is used to compile and load your class at run time with the line,

      Loader::Compile("$CHANSER_CLASSES/MyParticleCut.cpp");

You can now edit MyParticleCut.h 
