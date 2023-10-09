# WTools updates

- add 'Help' button to WTools GUI and have the tutorial linked to it (github wiki)

- remove the writings at the bottom right of the GUI: "WTools, by Eugenio Parise etc..."

- (time optimization issue only) Is it necessary to reopen eeglab for each subject and condition? 

Notes from Eugenio: EEGLAB non si riapre per ogni soggetto/condizione, ma fa un refresh (redraw) della GUI. Non so se sia necessario, ma siccome EEGLAB spesso lo fa quando lo si utilizza, ho pensato che era prudente metterlo in WTools (cioè chiamare il redraw di EEGLAB da WTools mented si fa l'importing dei soggetti).

Il refresh di EEGLAB dovrebbe essere ininfluente. Credo di aver capito che EEGLAB lo fa perché sulla sua interfaccia grafica mostra informazioni relative al dataset caricato (es. limiti delle epoche, numero di eventi...). Questo per WTools è ininfleunte, perché tutta la computazione avviene fuori da EEGLAB, cioè è fatta da scripts di WTools. Forse l'unico momento in cui i dataset sono caricati in EEGLAB è all'importing iniziale. In tal caso, basterebbe un unico refresh di EEGLAB (alla fine dell'importing) per evitare che EEGLAB mostri informazioni relative all'ultimo dataset caricato. Ma forse non c'è neppure bisogno di questo. Eliminiamo questi refresh e vediamo se ci sono conseguenze (es. EEGLAB mostra info relative a un qualche dataset).

- set the .spl selection as optional
Thoughts on implementation: A windows pops up asking if the user is interested in 3D Scalp maps. If no: the selection is skipped. If yes: the window pops up and they select the spl file.

- edit the message that pops up after a new project is created:
At the moment it reads "Please, copy all the files to transform (...) in the Export subfolder, then import them into EEGLab."
The name Export is a bit misleading, what about calling it Import?
Also, “then import them into EEGLab” is not really what users must actually do.
What about: "Please, copy all the files to import into the Import subfolder." Note: this will have cascade consequences and will impact compatibility with older projects created with previous versions of WTools.
In the tutorial, we advise the users (optionally) to open the data using the EEGLAB GUI to inspect the content and double check that all is as expected at the end of the import process.

- Import EEG: problem with function cond.m in C:\ProgramFiles\MATLAB\R2021a\toolbox\matlab\matfun
Thoughts on implementation: definire una funzione tipo loadcfg() che si occupa di caricare la configurazione dal path assoluto corretto e riferirsi sempre a quella

- Import EEG: Window with Set min/max Id should be removed

Notes from Eugenio: Questa l'ho creata per una richiesta particolare di Dora Kampis e non è mai più servita a niente. Permette di selezionare un range di epoche che si vogliono trasformare invece di trasformarle tutte, ma è davvero rarissimo che uno trasformi solo una parte delle epoche. Inoltre il numero di epoche NON È (ovviamente) identico da condizione a condizione e da soggetto a soggetto, quindi è pure difficile settare min e max epoch ID in modo che vadano bene per tutti i soggetti/condizioni.

- Import EEG: Time latency of trigger onset must be from the beginning of the segment. Leave the window blank to time lock to the onset of the *segment* (not stimulus, right?). To avoid confusing time and time points.

Notes from Eugenio: Frankly I do not remember what this means… we should double check the code to see what it does. It may be (but I am not sure) that in certain circumstances the script identifies the stimulus time lock with no user input (that’s why I wrote stimulus and not segment).

- Practical problem from Marco: I have already removed the flat four channels in my EEGLAB data, and now they are incompatible with the .sfp and .spl channel files (I am blocked by this error).
How to deal with this? It would be useful to indicate how to extract these files or edit them (easy with the .sfp but not with the .spl).

- Wavelet Transform: "Select subjects to analyze". The sentence in the GUI is incomplete.

- explain what is the number of cycles (double the EEGLAB one). What about changing the script to choose the same number used in EEGLAB (and as far as I know, in all the other softwares) and add in this tutorial a note to explain the change to previous Wtools users?

- After the display of “Saving file (this might take a while)” it would be useful to read “File saved!”

- Related: after each process is complete (Wavelet transformation, Difference, Grand average), it would be useful to read “DONE!” or something similar. Some scripts already do this, but others don’t. We have to make all scripts the same.
