# Manual:
1. Open a file either with the **Input** button or by dragging and dropping a file anywhere on the GUI
2. The file is immediately parsed for audio tracks:
   - If the file input does not have any audio tracks, it will prompt the user letting them know, and reset the GUI
   - If the file has at least 1 audio track, it will enable the codec selection menu
3. In this menu you can select an audio codec if your choice
4. After selecting a codec, click 'Codec Settings'
5. While every codec has a slightly different window, they are all basically the same, customize your the codec options and select 'Apply'
6. The program will enable the **Save File **button as well as **Add to Jobs List** and **Start Job**
   - **Save File** will allow you to edit the automatic saved path if you desire
   - **Add to Jobs List** will add your file/settings to the **Job Manager** window
   - **Start Job** will immediately start processing the file
7. That is the very _**basic**_ run down of **Manual** method

***

# Auto Encode Last Used Options:
_This will only become available once you have used the **Manual** processing feature_
1. Open a file via **Input** or **drag and drop**
2. Don't select your codec!
3. **Auto Encode Last Used Options** button will be enabled, click the button
4. The program will check if the input file is part of a container, 2 or more audio streams, or just a single audio stream
   - If it's a single audio stream it'll instantly start processing the file with the last used encoding options
   - If it is part of a container or contains 2 or more audio streams it'll pop up a mini track selection window that allows the user to select a track
5. This uses the same processing window as the **Manual** method


***

# Job Manager:
1. Open a file via **Input** or **drag and drop**
2. In this menu you can select an audio codec if your choice
3. After selecting a codec, click 'Codec Settings', select your settings, press apply
4. Instead of selecting **Start Job**, select **Add to Jobs List**
5. The **Job Manager** window will open and load your file with the settings you chose
6. You can save the job for later and load more jobs or process the jobs in this window

_More on this [here](https://github.com/jlw4049/FFMPEG-Audio-Encoder/wiki/Job-Manager)_


***


# Batch Processing:
1. Left click **Input** and select **Batch Process**, or select **File > File Batch**, or press hotkeys **CTRL + B**
2. A batch input window will open
3. In this window you can **drag and drop** files or input the files with the **Add Files** button
4. After words, select your codec, codec settings, then press **Add Jobs to Job Manager**

_More on this [here](https://github.com/jlw4049/FFMPEG-Audio-Encoder/wiki/Batch-Processing)_