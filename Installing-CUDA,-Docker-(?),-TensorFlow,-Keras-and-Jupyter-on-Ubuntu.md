Есть два варианта поднять jupyter: с докером и без докера. 
> Docker - Build, Ship, and Run Any App, Anywhere.

Идейно, докер создает виртуальную машину как VMware или VirtualBox, но в докер-контейнерах программы работают без потери производительности (в случае, когда хостовая ОС основана на ядре линукса) (и на windows 10 тоже нативно работает, но криво).

Мануал основан вот на этом: https://www.tensorflow.org/install/install_linux


# Вариант 1. Installing with native pip
1. ```
    sudo add-apt-repository ppa:graphics-drivers/ppa
    sudo apt-get update
    sudo apt-get install nvidia-375 nvidia-cuda-toolkit nvidia-modprobe git
    ```
2. Проверить, что заработала cuda: запустить `nvidia-smi`
3. Поставить CuDNN: https://developer.nvidia.com/cudnn – нужно зарегистрироваться, скачать отсюда https://developer.nvidia.com/rdp/cudnn-download из вкладки Download cuDNN v6.0 (April 27, 2017), for CUDA 8.0 два пакета:
    1. cuDNN v6.0 Runtime Library for Ubuntu 16.04 (Deb)
    2. cuDNN v6.0 Developer Library for Ubuntu 16.04 (Deb)

    и установить их через `sudo dpkg -i` (именно в таком порядке)
4. `sudo pip3 install numpy matplotlib Pillow tensorflow-gpu keras h5py jupyter tqdm`
5. Запустить командой `nohup jupyter notebook --ip=0.0.0.0 --port=80 --no-browser &`. Токен можно посмотреть, набрав `less output.log`

Все заработает, но будет не хватать кучи библиотек


#  Вариант 2. Installing with Docker
1. ```
    sudo add-apt-repository ppa:graphics-drivers/ppa
    sudo apt-get update
    sudo apt-get install nvidia-375 nvidia-cuda-toolkit nvidia-modprobe git
    ```
2. Проверить, что заработала cuda: запустить `nvidia-smi`
3. Поставить docker https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-using-the-repository (вариант amd64)
4. Поставить nvidia-docker: https://github.com/NVIDIA/nvidia-docker 
5. https://github.com/illusionww/docker-jupyter-nn-tools – сделать отсюда
    1. Build from Scratch
    2. Run (только замените `-p 8888:8888` на `-p 80:8888`)

Запустится контейнер, в котором будет уже установлено все вот это: https://github.com/illusionww/docker-jupyter-nn-tools/blob/master/Dockerfile


# Общая часть после любого из вариантов
1. Какой бы вариант не выбрали, в итоге у вас запускается jupyter notebook, теперь надо в него попасть. Jupyter при запуске выдаст вам подобный url: http://0.0.0.0:8888/?token=041100477038604ed3213860f09fcb3ed4ad2d3e8fbfe2c8. Это неправильный адрес, на самом деле нам нужно обращаться к серверу по его внешнему ip и по порту :80, потому что
    1. 0.0.0.0 обозначает, что мы готовы отдавать jupyter по вообще любому доступному каналу, по какому бы ip у нас его не попросили. На самом деле мы можем обращаться к серверу только по его внешнему ip
    2. стандартный порт для jupyter :8888, но стандартные настройки gcp держат закрытыми все порты, кроме :22 (ssh), :80 (http) :443 (https). В обоих вариантах я попросил вас смаппить jupyter на 80 порт, потому что это делает мануал проще))

    Итак, нужно найти в настройках инстанса внешний ip и обратиться через браузер просто к нему, например http://35.185.130.8/ (не обязательно указывать порт :80, когда вы в браузере не указываете порт и обращаетесь по http, всегда подразумевается порт 80). У вас спросят токен – введите токен из того url, который jupyter выдавал вам в начале этого пункта.
2. Проверьте, что в jupyter все хорошо. Выполните 
    ```
    from tensorflow.python.client import device_lib
    print(device_lib.list_local_devices())
    ```
    Если где-то в выводе есть `device_type: "GPU"` – значит все хорошо
3. После того, как jupyter запустился, можно закрыть терминал. До тех пор, пока вы не перезагрузите сервер, не нужно перезагружать jupyter и создавать новые контейнеры.