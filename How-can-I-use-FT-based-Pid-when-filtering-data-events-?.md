Using the Run_aFS.C scipt you can get the clas12reader object and tell it to use FT based as in clas12root,

       HipoData hdata;
       hdata.SetFile("/work/jlab/clas12data/pass1_test/skim8_005051.hipo");
       hdata.Reader()->useFTBased();

Using chanser_proof....
