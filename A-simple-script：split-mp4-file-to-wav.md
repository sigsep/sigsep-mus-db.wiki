need ffmpeg

please install ffmpeg

Each song is saved to the corresponding name in the folder

```python
import os

# os.system("ffmpeg -loglevel panic -i Aimee\ Norwich\ -\ Child.stem.mp4 -map 0:0 -vn mixture.wav ")

# your download musdb18 dir
musdb_path = "/PATH/TO/YOUR/musdb18"

# save split file dir ，Please create this dir before running
musdb_splittd_path = "/YOUR/SAVE/SPLIT_FILE_DIR/musdb18_split"


mp4_file_path = []

for i, j, k in os.walk(musdb_path):
    if len(j) == 0:
        for name in k:
            if name[0] != ".":
                mp4_file_path.append(i + "/" + name)
complete_count = 0
for mp4_path in mp4_file_path:
    mp4_dir_path = musdb_splittd_path + "/" + mp4_path.split("/")[-1]
    mp4_dir_path = mp4_dir_path.split('.stem.')[0].replace("&","").replace("(","").replace(")","").replace("'","").replace(","," ")

    os.mkdir(mp4_dir_path)
    print("start split : ", mp4_path)

    os.system("ffmpeg -loglevel panic -i " + mp4_path.replace(" ", "\ ").replace("&","\&").replace("(","\(").replace(")","\)").replace("'",r"\'") + " -map 0:0 -vn " + mp4_dir_path.replace(" ", "\ ") + "/" + "mixture.wav ")
    os.system("ffmpeg -loglevel panic -i " + mp4_path.replace(" ", "\ ").replace("&","\&").replace("(","\(").replace(")","\)").replace("'",r"\'") + " -map 0:1 -vn " + mp4_dir_path.replace(" ", "\ ") + "/" + "drums.wav ")
    os.system("ffmpeg -loglevel panic -i " + mp4_path.replace(" ", "\ ").replace("&","\&").replace("(","\(").replace(")","\)").replace("'",r"\'") + " -map 0:2 -vn " + mp4_dir_path.replace(" ", "\ ") + "/" + "bass.wav ")
    os.system("ffmpeg -loglevel panic -i " + mp4_path.replace(" ", "\ ").replace("&","\&").replace("(","\(").replace(")","\)").replace("'",r"\'") + " -map 0:3 -vn " + mp4_dir_path.replace(" ", "\ ") + "/" + "other.wav ")
    os.system("ffmpeg -loglevel panic -i " + mp4_path.replace(" ", "\ ").replace("&","\&").replace("(","\(").replace(")","\)").replace("'",r"\'") + " -map 0:4 -vn " + mp4_dir_path.replace(" ", "\ ") + "/" + "vocals.wav ")
    print("splitted :",mp4_path)
    complete_count += 1
    print("ccmplete count :",complete_count)