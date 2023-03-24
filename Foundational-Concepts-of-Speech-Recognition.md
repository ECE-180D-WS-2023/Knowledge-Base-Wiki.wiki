# Speech Recognition: Foundational Concepts from a Biological Perspective
## Intro
With the many computing advancements during the last 10-15 years, neural networks and deep learning have greatly advanced machine learning (ML) and its applications to many human-like tasks. One such avenue is speech recognition and tools such as Siri, Google Assistant, and Alexa to name a few are readily available to the public. These tools were made possible due to the vast amount of data but quantity alone is not sufficient when creating ML applications. From a young age we are able to understand speech so well even when we aren't exposed to millions of different samples, so why not look at how our own biology is able to perceive and process sound?
|![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/neil_speech_model.png)  |
|:--:|
| *Human Speech Transmission/Reception* |


## Speech Production (Vocal Cords/Vocal Tract)
The very first stage of the speech model process is the production of sound itself. This can be broken down into the following two components: vibration of the vocal cords and shape of the vocal tract.
![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/neil_lti_production.png)  
There are three types of source functions namely periodic, noisy, and both. For periodic sources, air from the lungs passes through our vocal cords creating a periodic vibration. Rather than having one specific frequency the pitch and its harmonics are also visible in the source function depicted above. To better explain pitch, consider the differences between a young child speaking with that of an opera singer. Regardless of what is being actually said the child’s voice will sound much higher than that of the opera singer. This is due to the rate of vibration or pitch of the vocal folds as the child will have a much higher frequency than the opera singer. Pitch varies and rough statistics are as follows:
|  |Low|Avg|High|
|---|---|---|---|
|Men|80|125|200|
|Women|150|225|350|
|Children|200|300|500|  


For noisy sources, there isn’t a clear set of frequency components and as a result doesn’t have a clear pitch. There are some sources that have slight periodic components mixed in with some noise. The phonemes (sounds) in English are created by one of these source functions and can be roughly classified into 3 categories: vowels as having periodic sources, semi-vowels (quite rare in English) with a mixture of periodicity and noise, and consonants being either periodic or noisy. These classifications are not unique to any specific person but the values of the pitch can greatly vary. What is more important for separating different phonemes is the shape of the vocal tract. A common approach is to model this as a transfer function  that modifes the vocal cord vibration and view it from a frequency spectrum perspective. Specifically the peaks or formant frequencies of this spectrum hold the relevant information of the sounds.
![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/neil_vocal_tract_tf.png)  
One of the challenging parts of speech recognition is that the formant frequency values are not consistent between men, women and children. The formants are based on the individual geometry of the vocal tract which varies in length, volume and shape from person to person. As formants are generally only analyzed for the case of vowels, another approach is required to identify consonants. Speech is not simply a concatenation of sounds but a more fluid as neighboring sounds affect one another. Consonants can then be identified based on how they tweak the starts and ends of vowels but can be difficult to discern as the duration of the sound is very short.

This shows the incredible way in which our brains work as two people speaking the same sound can each have their own unique biology resulting in different pitch of the vocal cords and different formant values yet we still perceive it as the same sound. For speech recognition this is quite the challenge and is where a large amount of data from different people and dialects plays a big role as there are no set in stone “truths” in speech production.  

## Spectrograms
Up until now speech has been treated using this linear model however we know that these sounds are ever changing and it’s due to this that taking a look at the whole signal we cannot treat it like an LTI system. Instead we must look at small segments and this is achieved through a process called windowing. The effect is analogous to slicing a portion of our speech and only looking at that piece. It’s not as simple as this as there are many considerations for the shape, length, and rate at which we window but the overarching idea is to continually look at small segments of our speech signal. Together this windowing and frequency transform (Short Time Fourier Transform or STFT) can be plotted into a figure called a spectrogram which holds 3-axes of information.  
![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/neil_sample_spectrogram.png)  
Along the bottom we have the various windowed segments which may have some overlap (in fact they usually do to meet reconstruction and avoid aliasing). Moving up is the frequency spectrum and the intensity of the gray scale indicates which value has a greater magnitude. By modifying the parameters of our window we get a different plot indicating things like formant frequencies, pitch, and their harmonics. These changes allow us to further augment our original data and together serve as data into the various machine learning algorithms that have been developed up until today.  
## Ears and MFCC
So far the primary focus has been on speech production and some of the modifications that can be made through digital signal processing techniques like the STFT. However this begs the question about how our actual ears process speech and if there might be a better method to employ. Our eardrums vibrate based on the incoming sound and propagate this through the cochlea. The rate of vibration causes specific cochlear hairs to resonate which transmits this signal to our brain. From our current understanding of this process, the cochlea sends the frequency components of the auditory signal to the brain but there is a slight nuance to this. Frequencies are not scaled linearly as the amount of bandwidth associated increases with higher frequencies and is somewhat logarithmic in nature. In other words we are more sensitive to changes in lower frequencies than higher ones that are harder to distinguish.  
![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/neil_cochlea.png)  
To mimic this behavior of the ear we instead look at things from the Mel-scale and apply a transformation called the Mel-Frequency Cepstral Coefficients (MFCC). Specifically, frequency components of our signal are converted to Mels through a logarithmic process. The reasoning lies in our sensitivity to perceiving differences in lower frequencies easier than in higher ones even if the differences in Hertz are the same. For example we can distinctly notice the differences between a 500 Hz and 1000 Hz tone but is much harder for a 10,000 Hz and 10,500 Hz tone. In turn this rescaling to model our own human biology has empirically improved the error rates of machine learning models. 

![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/neil_mel_scale2.png)   
## Conclusion  
Speech recognition like all other machine learning models rely heavily on the input data. Many results through neural networks are largely empirical and can be difficult to ground in sound theory of why they work well. Treating them like black boxes is not that different from our understanding of the brain but we do have a lot of control over the types of inputs that are being fed into these models. Understanding how speech production and hearing works in humans gives that much needed context and serves as a guide for how a machine can also go about recognizing and processing sounds. By no means is this all that is required as sound identification is often compared with our knowledge about the language itself. A linguistic perspective can provide insight about which sounds can go together, structures of sentences and things of this nature to further improve the accuracy of speech recognition software. Topics like Natural Language Processing can be a next step to explore if this is of interest to you but from a biological perspective, hopefully this article has given you some of the important intuition needed to understand one part of speech processing. 
## Sources  
https://theaisummer.com/speech-recognition/  

https://www.analyticsvidhya.com/blog/2022/03/a-comprehensive-overview-on-automatic-speech-recognition-asr/  

Rabiner, L. R., & Schafer, R. W. (2011). Theory and applications of Digital Speech Processing. Pearson/Prentice Hall.   

Abeer, A (2023) ECE M214A Lecture Slides

Word Count: 1332
