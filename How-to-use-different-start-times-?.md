
Different methods for defining the event start time may be used. This is done by loading a StartTimeAction to PreTopoActions when configuring the FinalState object.

The most common will be to just use the Event Builder particle vertex time, which corrects the EventBuilder start time for individual particle vertex position,
  
      auto FS = someone::Pi4::Make("NONE","ALL");
      ....
      ///StartTime
      StartTimeAction st("EBStartTime",new C12StartTimeFromVt());
      FS->RegisterPreTopoAction(st);

If you are using the Forward Tagger for start time i.e. REC::FTParticle::vt

      ///StartTime
      StartTimeAction st("EBStartTime",new C12StartTimeFromVtFTB());
      FS->RegisterPreTopoAction(st);


If you just want to use EB start time without vertex correction

      ///StartTime
      StartTimeAction st("EBStartTime",new C12StartTime());
      FS->RegisterPreTopoAction(st);

Or FT based

      ///StartTime
      StartTimeAction st("EBStartTime",new C12StartTimeEBFTB());
      FS->RegisterPreTopoAction(st);


You may add you own class deriving from C12StartTime by defining the function 

       Double_t withParticle(CLAS12Particle* p) const

Where p is the particle to have the start time subtracted.

A more advanced example is given in C12StartTimeFromParticle, which allows you to specify which particle to take the start time from and recaclulates it for each combitorial event. This is useful in case you want to analyse events with more than 1 electron candidate for example.

      ///StartTime
      StartTimeAction st("EBStartTime",new C12StartTimeWithParticle("Electron"));
      FS->RegisterPreTopoAction(st);

This method also corrects for the vertex position of each particle.

A further option is to give a selection of particles and use the one with the highest momenta

      StartTimeAction st("StartTime",new C12StartTimeFromHighMomentum("Electron:Pip:Pim"));
      FS->RegisterPreTopoAction(st);
