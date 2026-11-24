# Dokumentasi Fitur Validasi dan Riwayat Password

## 1. Deskripsi
Fitur ini menambahkan aturan keamanan pada menu ubah kata sandi akun pengguna. Sistem memastikan kata sandi baru memiliki panjang minimal 4 karakter, tidak boleh sama dengan kata sandi yang sedang aktif, dan tidak boleh menggunakan kata sandi yang pernah tersimpan dalam riwayat.

## 2. Perubahan

### Database
Pembuatan tabel baru dan dua query pendukung di database swb.

1. Tabel riwayat kata sandi
File migrasi pada lib/db/migration/20261123_password_history.sql baris 4 sampai 13.
```sql
CREATE TABLE IF NOT EXISTS swb.EACUPH (
  AACUPHID  BIGINT(20)   NOT NULL AUTO_INCREMENT COMMENT 'Password History Id',
  AACUID    BIGINT(20)   NOT NULL COMMENT 'User Id',
  AACUPHPW  VARCHAR(64)  NOT NULL COMMENT 'Password Hash',
  AACUPHDTP DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP() COMMENT 'Posting Date',
  PRIMARY KEY (AACUPHID),
  KEY FK_ACU2ACUPH_SF (AACUID),
  CONSTRAINT FK_ACU2ACUPH_SF FOREIGN KEY (AACUID) REFERENCES swb.EACU (AACUID) ON UPDATE RESTRICT ON DELETE CASCADE
) ENGINE=InnoDB COMMENT='User Password History';
```

2. Query verifikasi riwayat kata sandi
Pendaftaran query 253011 dcafCheckPasswordHistory untuk mengecek kecocokan hash baru dengan riwayat.
```sql
select
  count(*) 'matchCount'
from
  EACUPH t0
  inner join EACU t1 on t1.AACUID = t0.AACUID
where
  t1.AACUNAME = ?
  and t0.AACUPHPW = password(?)
```

3. Query penyimpanan kata sandi lama
Pendaftaran query 253012 dcafInsertPasswordHistory untuk menyalin hash lama ke tabel riwayat.
```sql
insert into EACUPH (AACUID, AACUPHPW)
select
  t0.AACUID, t0.AACUPASS
from
  EACU t0
where
  t0.AACUNAME = ?
  and t0.AACUPASS = password(?)
```

### Backend
Modifikasi controller Account pada lib/perl/DCAF/Controller/Account.pm baris 243 sampai 284 di dalam operasi changePassword.
Bagian ini memproses validasi panjang karakter, perbandingan kata sandi lama, pengecekan ke tabel riwayat, dan pencatatan riwayat baru.
```perl
if (length($vpassn1) < 4) {
    $ros->{q}->{e}->{status} = 400;
    $ros->{q}->{e}->{num} = '10';
    $ros->{q}->{e}->{msg} = "Password minimal 4 karakter.";
    die;
};

if ($vpassn1 eq $vpasso) {
    $ros->{q}->{e}->{status} = 400;
    $ros->{q}->{e}->{num} = '11';
    $ros->{q}->{e}->{msg} = "Password baru tidak boleh sama dengan password lama.";
    die;
};

# Check password history
my $rhhist_res = {};
$ros->q2j('dcafCheckPasswordHistory', {
    login => $vuser,
    newpassword => $vpassn1
}, { hashed => 1 }, $rhhist_res);
my $rhhist = shift @{$rhhist_res->{result}->{body}};
if ($rhhist && ($rhhist->{matchCount} || 0) > 0) {
    $ros->{q}->{e}->{status} = 400;
    $ros->{q}->{e}->{num} = '12';
    $ros->{q}->{e}->{msg} = "Password pernah digunakan sebelumnya. Silakan gunakan password lain.";
    die;
};

# Save current password to history before updating
my $roq_hist = DCAF::Query->new(
    q => $ros->{q},
    name => 'dcafInsertPasswordHistory',
    data => {
        login => $vuser,
        password => $vpasso
    }
);
$roq_hist->run;
```

### Frontend
Modifikasi form ubah kata sandi pada web/dev/dcaf/src/pages/PAccount.vue baris 67 sampai 71 serta baris 88 sampai 91.
Bagian ini memberikan peringatan langsung di layar pengguna saat mengetik.
```javascript
// Validasi pada input kata sandi baru
:rules="[
  val => !!val && val.length > 0 || 'Required',
  val => val && val.length >= 4 || 'Password minimal 4 karakter',
  val => val !== passo || 'Password baru tidak boleh sama dengan password lama'
]"

// Validasi pada input konfirmasi kata sandi
:rules="[
  val => !!val && val.length > 0 || 'Required',
  val => val === passn1 || 'Konfirmasi password tidak cocok'
]"
```

## 3. Hasil Pengujian Frontend

### Validasi Minimal 4 Karakter
Tampilan pesan peringatan saat kata sandi baru diisi kurang dari 4 karakter.
<img width="645" height="266" alt="image" src="https://github.com/user-attachments/assets/852d5478-526b-48c7-92e1-1d12736645e7" />


### Validasi Kata Sandi Sama dengan Kata Sandi Lama
Tampilan pesan peringatan saat kata sandi baru diisi sama persis dengan kata sandi saat ini.
<img width="552" height="230" alt="image" src="https://github.com/user-attachments/assets/254aa089-efe8-4d1b-a8ae-83e5ac6d8c68" />

### Berhasil Ubah Kata Sandi
Tampilan konfirmasi sukses saat kata sandi berhasil diperbarui dan dialihkan ke halaman utama.
<img width="599" height="712" alt="image" src="https://github.com/user-attachments/assets/9f7a1712-9eef-43e6-90d8-d9b7bdcce9fb" />

