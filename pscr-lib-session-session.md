#  ## Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!pscr

- Class name:session

- ## Namespace:

   cookiesprivate mixed cookies

-  **private**  backendprivate mixed backend

-  **private**  settingsprivate mixed settings

-  **private**  instanceprivate mixed instance

- ##  **private**Methods

   *mixed pscr::*()

-  **public**\* This method is **static**.  \_\_getmixed
  pscr::\_\_get(mixed key)

-  **public** # Arguments\*key **mixed**  \_\_setmixed
  pscr::\_\_set(mixed key, mixed value)

-  **public** # Arguments*key **mixed***value **mixed**
   \_\_constructmixed pscr::\_\_construct()

-  **private**  send_cookies_to_clientmixed
  pscr::send_cookies_to_client()

-  **public**  authenticatedmixed pscr::authenticated()

-  **public**  set_authenticatedmixed
  pscr::set_authenticated()

-  **public**  unauthenticated_one_way_encryptmixed
  pscr::unauthenticated_one_way_encrypt(mixed key, mixed value)

-  **public** # Arguments*key **mixed***value **mixed**
   unauthenticated_two_way_encryptmixed
  pscr::unauthenticated_two_way_encrypt(mixed key, mixed value)

-  **public** # Arguments*key **mixed***value **mixed**
   one_way_encryptmixed pscr::one_way_encrypt(mixed key, mixed value)

-  **public** # Arguments*key **mixed***value **mixed**
   verify_one_way_hashmixed pscr::verify_one_way_hash(mixed value,
  mixed hash)

-  **public** # Arguments*value **mixed***hash **mixed**
   two_way_encryptmixed pscr::two_way_encrypt(mixed key, mixed value)

-  **public** # Arguments*key **mixed***value **mixed**
   set_private_keymixed pscr::set_private_key(mixed value)

-  **public** # Arguments\*value **mixed**
   set_public_keymixed pscr::set_public_key(mixed value)

-  **public** # Arguments\*value **mixed**
   generate_two_way_key_pairmixed pscr::generate_two_way_key_pair()

-  **public**  unauthenticated_decryptmixed
  pscr::unauthenticated_decrypt(mixed key)

-  **public** # Arguments\*key **mixed**  decryptmixed
  pscr::decrypt(mixed key)

-  **public** # Arguments\*key **mixed**
   \_decryptmixed pscr::\_decrypt(mixed encrpytion_key, mixed key)

-  **private** # Arguments*encrpytion_key **mixed***key
  **mixed**  \_one_way_encryptmixed pscr::\_one_way_encrypt(mixed
  key, mixed value)

-  **private** # Arguments*key **mixed***value **mixed**
   closemixed pscr::close()

-  **public**
