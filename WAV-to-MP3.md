aws s3 sync s3://transients-devel . // sync s3 to local


for f in *.wav; do lame $f mp3/$f.mp3; done // batch convert wav to mp3


for i in *.mp3; do mv "$i" "${i/.wav/}"; done // replace '.wav' with '' (empty)


aws s3 sync . s3://transients-devel // sync local to s3

References: 

http://digifesto.com/2013/04/16/bash-script-for-converting-all-wav-files-in-a-directory-to-mp3/

http://askubuntu.com/questions/377438/how-can-i-recursively-delete-all-files-of-a-specific-extension-in-the-current-di

http://apple.stackexchange.com/questions/22803/converting-wav-to-mp3-using-lame-and-automator

http://apple.stackexchange.com/questions/75114/any-easy-way-to-search-for-replace-characters-in-jpg-file-names-in-a-folder

