Soal 1 (Time Series – dataset B1):
Model LSTM dibangun untuk memprediksi kualitas udara (AT) 1 jam ke depan berdasarkan data 5 jam sebelumnya. 
Proses meliputi EDA, normalisasi, sliding window, dan pembagian data 80:10:10, dilanjutkan pembangunan model baseline dan modifikasi, 
lalu evaluasi menggunakan MAE, MSE, dan R².

Bagian G:
Apakah problem ini mungkin menggunakan time series
multivariate, bagaimana mengetahui apakah problem tersebut dapat menjadi multivariate?

Soal 2 (Autoencoder – dataset B23):
Autoencoder dikembangkan untuk membersihkan citra yang diberi noise Gaussian (mean 0, std 0.1). 
Data diresize menjadi 100×100, dibagi 80:10:10, ditambahkan noise, kemudian dilakukan pelatihan model baseline dan modifikasi, 
dengan evaluasi hasil menggunakan SSIM.

Soal 3 (GAN – dataset B23):
Model GAN dibangun untuk menghasilkan citra sintetis dengan arsitektur generator dan discriminator sesuai baseline, 
lalu dimodifikasi melalui perubahan arsitektur atau hyperparameter. 
Evaluasi dilakukan menggunakan FID untuk menilai kualitas dan realisme citra yang dihasilkan.