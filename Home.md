Console version this application called backupmsoutlook
* repository https://github.com/MarekOtulakowski/backupmsoutlook
* can be run as service in a standard windows scheduler (recommend program for backup in background, "set and forget" :) 

***About project***
* Bellow description only backupmymail (this project site)
* Backup My Mail is a simple GUI for hobocopy(c) program download from https://github.com/candera/hobocopy/downloads website
* This program copy all pst files from default Microsoft Outlook profile to backup folder.
* Support MS Outlook 2007, 2010, 2013 

***About scheduler***
* BackupMyMail >= v1.3.2.3 (below description)
* When program starting, automatic set next start backup. Required "Every run" checked (eg. 1,2,...,n hour, day, week) must be checked

***Attention***
* Program requred administration account for work.
* If you MS Outlook using pst archive files from other drive then system partition eg. ("D" yours hard disc partition) turn eariel shadow copy for this partition -> http://www.sevenforums.com/tutorials/330-system-protection-turn-off.html (solution for Windows 7)
* If you MS Outlook using pst archive files from network share eg. (\\server\share\archive.pst) you must use "not use vss" option (checkbox on tab other) and MS Outlook must be disable when run it.
* For option "Use vss shadow copy", program Hobocopy(c) allows copy pst files, even when they are in use. This console application copy files from VSS (Volume Shadow Copy). 
* Shadow copy created when program start... 
* Description http://www.howtogeek.com/howto/windows-vista/backupcopy-files-that-are-in-use-or-locked-in-windows/

***Description backupmymail on other site, eariel version***
* Program description on this http://www.addictivetips.com/microsoft-office/schedule-backup-of-outlook-pst-file-with-backup-my-mail/ 
* http://www.cbsnews.com/8301-505143_162-28652631/back-up-your-outlook-pst-to-prevent-a-total-loss-of-email/?tag=bnetdomain
* other languages
* (German) on this http://www.golem.de/1110/86924.html
* (Portuguese) on this http://pplware.sapo.pt/windows/software/backup-my-mail-backups-periodicos-do-outlook/
* (Italian) on this http://www.geekissimo.com/2011/10/14/backup-my-mail-eseguire-backup-automatico-email-calendari-contatti-outlook/ 
* http://news.swzone.it/news/30575_Backup_automatico_di_Outlook_con_Backup_my_Mail.html

***Path to log***
* Default path to log file in Windows Vista/7 this C:\Users\USER-NAME\AppData\Local\logBackupMyMail.txt
* Windows XP this C:\Documents and Settings\<user name>\Local Settings\Application Data\logBackupMyMail.txt

***Icon information***
* If program don't set schedule then icon is orange.
* If program set schedule the icon is green.
* If program running backup the icon is blue.

View program
v.1.2.2
tab backup

![tab-backup-v1.2.2](https://lh3.googleusercontent.com/-GdNjULCp100/VQWRvskiSAI/AAAAAAAAEls/iPaamhUnuts/w469-h364-no/tab-backup-v1.2.2.jpg)

tab schedule

![tab-schedule-v1.2.2](https://lh4.googleusercontent.com/-DCESefo6eY4/VQWRx9Cqc7I/AAAAAAAAEks/VCynhg6htZE/w472-h364-no/tab-schedule-v1.2.2.jpg)

tab restore

![tab-restore-v1.2.2.jpg](https://lh6.googleusercontent.com/-Z6zqfuFQktM/VQWRxTS-54I/AAAAAAAAEkw/c4fgcXfN2k8/w467-h366-no/tab-restore-v1.2.2.jpg)

***Restore procedure:***
* //don't use MS Outlook during restore procedure (cannot overrite actual using file)
* 1. Select path to *.reg file and push button "Restore MS Outlook registy"
(override actual setting in windows registry) - restore optional step
* 2. Select path to *.xml file and push button "Read pst info"
(program read all path to orignal pst location and last backup) - restore require step
* 3. Restore pst: - restore user choose step
* a) Push button "Restore only default pst" if you want restore only default pst file (actual mail)
* b) Push button "Restore all pst (default + all archive) if you want restore all pst file
* //if the pst files are not small, this procedure will take some time (look on label in left corner)
disadvantage of this recovery is that the version of Outlook and a user name and file locations pst must be the same as when making copies.
* WHEN PST IS RECEIVE MS OUTLOOK MUST BE DISABLE (LOCKED FILES)

tab others (settings in v.1.3.2.0 beta 3]
![tab-others-v1.2.3.1.jpg](https://lh6.googleusercontent.com/-Srp5wF8gcm4/VQhz_vC51uI/AAAAAAAAEmE/ZL9ZNQirXSo/w434-h356-no/tab-others-1.3.2.0-beta3.jpg)

icon tray

![tray-menu.jpg](https://lh3.googleusercontent.com/-5K3KpG2Yzf0/VQWRy0AMvuI/AAAAAAAAEko/fTs4sBMAUtU/w197-h97-no/tray-menu.jpg)

![tooptip-terminate.jpg](https://lh3.googleusercontent.com/-XV-dA0unRYM/VQWRyirUArI/AAAAAAAAEkg/oenelf0AFhI/w216-h102-no/tooptip-terminate.jpg)

![tooptip-successful.jpg](https://lh5.googleusercontent.com/-yKUiFvkSW4o/VQWRyWpH_xI/AAAAAAAAEkY/bPUc9gDL3X0/w207-h98-no/tooptip-successful.jpg)

example file settingsBackupMyMail.xml

![settings-file.jpg](https://lh6.googleusercontent.com/-_tCZeID5COE/VQWRu6cBjOI/AAAAAAAAElo/z02Da_ZzGqo/w853-h294-no/settings-file.jpg)

example file infoAboutMSOutlook.xml.

![infoAboutMSOutlook_v1.2.2.jp](https://lh4.googleusercontent.com/-Xuku3Led2HY/VQWRt0keaVI/AAAAAAAAElo/-INUkNlsPzU/w778-h327-no/infoAboutMSOutlook_v1.2.2.jpg)

example file logBackupMyMail.txt

![logBackupMyMail.txt_v1.2.2.jpg](https://lh4.googleusercontent.com/-OzMDFIaAFcA/VQWRukzloSI/AAAAAAAAElo/AWvaqxkWWKo/w781-h415-no/logBackupMyMail.txt_v1.2.2.jpg)

example file backupSettings.reg

![backupSettings.reg_v1.2.2.jpg](https://lh3.googleusercontent.com/-L_8UqBWI3rk/VQWRtdJuUMI/AAAAAAAAElo/PzVCn1LvFHM/w787-h418-no/backupSettings.reg_v1.2.2.jpg)

# About builds
setup-backupmymail-v1.3.zip
* Revised descriptions in English (thanks Bart)

source_backupmymail_v1.3.zip
* source code for v.1.3

setup-backupmymail-v1.3.1-beta.zip
* adding support for MS Outlook 2013 (only POP3 account) for IMAP account don't copy default store mail (*.ost file)

source-backupmymail_v1.3.1-beta.zip
* source code for v.1.3.1

setup-backupmymail-v1.3.2.0-beta1.zip
* setup for v.1.3.2.0 beta 1

source_backupMyMail_v1.3.2.0_beta1.zip
* source for v.1.3.2.0
* add autostart option (others tab) temporary for administrator users (program auto start if administrator user login)

setup-backupmymail-v1.3.2.0_beta2.zip
* setup for v.1.3.2.0 beta 2
* fixed scheduler (part 1)
* fixed close program after close window
* add strong name application

todo for 1.3.2.0 beta 3
* edit schedule (changing minuts)
* close program when windows is shutdown (actually user must program closed)
* more testing

setup-backupmymail-v1.3.2.0_beta3.zip
* add close program when windows is closing
* remove unnecessary comments

setup-backupmymail-v1.3.2.3.zip
* click mouse on icon in taskbar activate window
* automatic set scheduler if set "every" (for backups if does't run)

setup-backupmymail-v1.3.2.4.zip
* allow running one instance of program

setup-backupmymail-v1.3.3.0.zip
* small optimalize code
* signing files using OpenSource certificate

setup-backupmymail-v1.3.3.0.zip
* signing files using OpenSource certificate + optimization using vs 2013

setup-backupmymail-v1.3.3.2.exe
* refactoring and optimize code + fix scheduler (every hours) - version 1.3.3.2

setup-backupmymail-v1.3.3.3.exe
* fixed schtasks.exe when windows is closing (for configuration Windows + antywirus "Kaspersky Pure(R)")

setup-backupmymail-v1.3.3.4.exe
* fixed re run "backup now" action after click button "terminate backup"