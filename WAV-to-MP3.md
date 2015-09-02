aws s3 sync s3://transients-devel . // sync s3 to local


for f in *.wav; do lame $f mp3/$f.mp3; done // batch convert wav to mp3


for i in *.mp3; do mv "$i" "${i/.wav/}"; done // replace '.wav' with '' (empty)


aws s3 sync . s3://transients-devel // sync local to s3