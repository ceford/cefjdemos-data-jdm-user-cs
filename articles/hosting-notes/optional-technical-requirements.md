<!--
{
    "source": "https://docs.joomla.org/J4.x:Optional_Technical_Requirements",
    "title": "Voliteln\u00e9 technick\u00e9 po\u017eadavky",
    "description": " ",
    "author": ""
}
-->

Tato stránka uvádí *volitelné* technické požadavky, které nejsou nutné
k instalaci a spuštění systému Joomla!, ale jsou vyžadovány některými interními
rozhraními API. Seznam byl vytvořen pro Joomla 4.

| Položka                   | Popis                                                                                                                                           |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **Aplikace**              |                                                                                                                                                 |
| JApplicationDaemon        | Vyžaduje PHP `ext/pcntl` a `ext/posix`                                                                                                           |
| **Archivy**               |                                                                                                                                                 |
| BZ2                       | Vyžaduje PHP `ext/bz2`                                                                                                                           |
| GZip                      | Vyžaduje PHP `ext/zlib`                                                                                                                          |
| Zip                       | Vyžaduje PHP `ext/zip` nebo `ext/zlib`                                                                                                           |
| **Mezipaměť**             |                                                                                                                                                 |
| APC                       | Vyžaduje PHP `ext/apc` v PHP 5.3 nebo 5.4, `ext/apcu` v PHP 5.5 nebo 5.6, v PHP 7.x není podporováno (Poznámka: TOTO JE NUTNÉ OVĚŘIT)       |
| APCu                      | Vyžaduje PHP `ext/apcu` v PHP 5.3+                                                                                                               |
| CacheLite                 | Vyžaduje balíček PEAR Cache_Lite (testováno s verzí 1.7.16, bude fungovat s verzí 1.8)                                                          |
| Memcache                  | Vyžaduje PHP `ext/memcache` a server Memcache (Poznámka: Rozšíření Memcache není kompatibilní s PHP 7.x)                                      |
| Memcached                 | Vyžaduje PHP `ext/memcached` a server Memcached                                                                                                  |
| Redis                     | Vyžaduje PHP `ext/redis` a server Redis                                                                                                          |
| Wincache                  | Vyžaduje PHP `ext/wincache` (pouze Windows)                                                                                                      |
| XCache                    | Vyžaduje PHP `ext/xcache`                                                                                                                        |
| **Klientské adaptéry**    |                                                                                                                                                 |
| LDAP                      | Vyžaduje PHP `ext/ldap`                                                                                                                          |
| HTTP/Curl                 | Vyžaduje PHP `ext/curl`                                                                                                                          |
| HTTP/Socket               | Vyžaduje povolenou funkci PHP `fsockopen()`                                                                                                      |
| HTTP/Stream               | Vyžaduje funkci PHP `fopen()` a povolené `allow_url_fopen`                                                                                       |
| **Kryptografie**          |                                                                                                                                                 |
| JCrypt                    | Vyžaduje PHP `ext/mcrypt` pro všechny šifry kromě SodiumCipher, která vyžaduje `ext/sodium`                                                     |
| JKeychain                 | Vyžaduje PHP `ext/openssl`                                                                                                                       |
| **Databáze**              |                                                                                                                                                 |
| Microsoft SQL Azure       | Vyžaduje PHP `ext/sqlsrv` (rozšíření pro PHP 5.x podporuje pouze Windows, pro PHP 7.x je k dispozici verze rozšíření kompatibilní s Linuxem) |
| Microsoft SQL Server      | Vyžaduje PHP `ext/sqlsrv` (rozšíření pro PHP 5.x podporuje pouze Windows, verze rozšíření kompatibilní s Linuxem je k dispozici pro PHP 7.x) |
| MySQL                     | Vyžaduje PHP `ext/mysql` (v PHP 7.x není podporováno)                                                                                             |
| MySQLi                    | Vyžaduje PHP `ext/mysqli`                                                                                                                     |
| Oracle                    | Vyžaduje PHP `ext/pdo` s podporou Oracle (k dispozici pouze pro 3PD; CMS s ním nebude fungovat)                                                |
| PDO MySQL                 | Vyžaduje PHP `ext/pdo` s podporou MySQL                                                                                                     |
| PostgreSQL                | Vyžaduje PHP `ext/pgsql`                                                                                                                      |
| SQLite                    | Vyžaduje PHP `ext/pdo` s podporou SQLite (k dispozici pouze pro 3PD; CMS s ním nebude fungovat)                                                |
| **Obrázek**                 |                                                                                                                                                 |
|                           | Vyžaduje PHP `ext/gd`                                                                                                                         |
|                           | Vyžaduje PHP `ext/fileinfo`                                                                                                                   |
| **Relace**               |                                                                                                                                                 |
| APC                       | Vyžaduje PHP `ext/apc` v PHP 5.3 nebo 5.4, `ext/apcu` v PHP 5.5 nebo 5.6, v PHP 7.x není podporováno (Poznámka: TOTO JE TŘEBA OVĚŘIT)               |
| Memcache                  | Vyžaduje PHP `ext/memcache` a server Memcache (Poznámka: Rozšíření Memcache není kompatibilní s PHP 7.x)                               |
| Memcached                 | Vyžaduje PHP `ext/memcached` a server Memcached                                                                                           |
| Wincache                  | Vyžaduje PHP `ext/wincache` (pouze Windows)                                                                                                    |
| XCache                    | Vyžaduje PHP `ext/xcache`                                                                                                                     |
| **VOLITELNÁ VYLEPŠENÍ** |                                                                                                                                                 |
| **Řetězec**                |                                                                                                                                                 |
| mbstring                  | Povolte PHP `ext/mbstring`, aby knihovna phputf8 mohla používat nativní funkce                                                                     |

*Přeložil openai.com*