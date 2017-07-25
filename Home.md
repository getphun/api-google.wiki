Modul ini mebuat service `google` yang bisa di akses dari kontroler dengan perintah `$this->google->{method}`. Beberapa method  yang ada di service ini adalah:

1. [addScope](#addscopename-scopes)
1. [buildToken](#buildtokenname)
1. [createAccount](#createaccountname-scopesnull-sa_filenull)
1. [forRAnalytics](#forranalyticssa_filenull)

## addScope($name, $scopes)

Menambah scope ke google api client.

```php
/**
 * @param string $name Internal client name.
 * @param string|array $scopes Daftar scope yang akan ditambahkan
 */
```

## buildToken($name)

Menambahkan token ke google api client dari cache token yang masih aktif, atau token baru yang digenerasi.
Fungsi ini akan menambahkan token ke google api client dari cache jika masih atif, atau akan mengambil token
baru jika cache sudah tidak lagi aktif.

```php
/**
 * @param string $name Internal client name
 */
```

## createAccount($name, $scopes=null, $sa_file=null)

Membuat google api client baru dengan nama `$name`. Fungsi ini akan memanggil `addScope` dan `buildToken` secara berurutan.

```php
/**
 * @param string $name Internal client name.
 * @param array|string $scopes Daftar scope yang akan ditambahkan ke client
 * @param string $sa_file Service account json file. default api-google.json
 * @return object google api client
 */
```

## forRAnalytics($sa_file=null)

Mengambil google api client untuk google analytics. Fungsi ini akan membuat google api client baru dengan nama `r-ga`.

```php
/**
 * @param string $sa_file Service account file. Default `api-google.json`.
 * @return object google api client.
 */
```

## getGAClient()

Membuat dan mengembalikan ga client service.

```php
/**
 * @return object instanceOf Google_Service_Analytics
 */
```