Welcome to the FileBrowser wiki!
This is a resource management software used to replace windows operating system resource manager. There are currently several bugs in the software that have not come and been refined yet:

(1) There is still a problem with the algorithm for automatically adjusting the width of the tree-shaped directory. After the directory with the longest length is deleted, the adjustment of its width is buggy. After the directory name is modified, its length is not updated.

(2) Several important functions are not added

        1) usb disk support, the project already has code, only the development interface to provide the relevant call button

        2) File preview function. Achieve the mouse to move the file above, preview the contents of the file automatically

        3) Multi-label folder management functions to develop the appropriate controls, such as Chrome multi-label, making each Myfilebrowser run as an independent process to improve the stability of the program.

        4) open source document search framework to join lusense. net project Provide as chrome in general. The browser's search bar in the address bar features instant search

        5) document plug-in system has not been introduced. Introduced such as sharpdevelop type plug-in system. Provide loosely coupled software architecture and development foundation. For software new features to join and bug control, provide a better way.

        6) Set the function to provide. Provide user-set save function. Based on xml this job has not done yet