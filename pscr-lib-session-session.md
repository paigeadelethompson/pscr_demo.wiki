##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!pscr\lib\session\session
===============
* Class name:session
* Namespace:\pscr\lib\sessionProperties
----------
###cookiesprivate mixed cookies



* Visibility: **private**
###backendprivate mixed backend



* Visibility: **private**
###settingsprivate mixed settings



* Visibility: **private**
###instanceprivate mixed instance



* Visibility: **private**Methods
-------
###_mixed pscr\lib\session\session::_()



* Visibility: **public*** This method is **static**.
###__getmixed pscr\lib\session\session::__get(mixed key)



* Visibility: **public**#### Arguments*key **mixed**
###__setmixed pscr\lib\session\session::__set(mixed key, mixed value)



* Visibility: **public**#### Arguments*key **mixed***value **mixed**
###__constructmixed pscr\lib\session\session::__construct()



* Visibility: **private**
###send_cookies_to_clientmixed pscr\lib\session\session::send_cookies_to_client()



* Visibility: **public**
###authenticatedmixed pscr\lib\session\session::authenticated()



* Visibility: **public**
###set_authenticatedmixed pscr\lib\session\session::set_authenticated()



* Visibility: **public**
###unauthenticated_one_way_encryptmixed pscr\lib\session\session::unauthenticated_one_way_encrypt(mixed key, mixed value)



* Visibility: **public**#### Arguments*key **mixed***value **mixed**
###unauthenticated_two_way_encryptmixed pscr\lib\session\session::unauthenticated_two_way_encrypt(mixed key, mixed value)



* Visibility: **public**#### Arguments*key **mixed***value **mixed**
###one_way_encryptmixed pscr\lib\session\session::one_way_encrypt(mixed key, mixed value)



* Visibility: **public**#### Arguments*key **mixed***value **mixed**
###verify_one_way_hashmixed pscr\lib\session\session::verify_one_way_hash(mixed value, mixed hash)



* Visibility: **public**#### Arguments*value **mixed***hash **mixed**
###two_way_encryptmixed pscr\lib\session\session::two_way_encrypt(mixed key, mixed value)



* Visibility: **public**#### Arguments*key **mixed***value **mixed**
###set_private_keymixed pscr\lib\session\session::set_private_key(mixed value)



* Visibility: **public**#### Arguments*value **mixed**
###set_public_keymixed pscr\lib\session\session::set_public_key(mixed value)



* Visibility: **public**#### Arguments*value **mixed**
###generate_two_way_key_pairmixed pscr\lib\session\session::generate_two_way_key_pair()



* Visibility: **public**
###unauthenticated_decryptmixed pscr\lib\session\session::unauthenticated_decrypt(mixed key)



* Visibility: **public**#### Arguments*key **mixed**
###decryptmixed pscr\lib\session\session::decrypt(mixed key)



* Visibility: **public**#### Arguments*key **mixed**
###_decryptmixed pscr\lib\session\session::_decrypt(mixed encrpytion_key, mixed key)



* Visibility: **private**#### Arguments*encrpytion_key **mixed***key **mixed**
###_one_way_encryptmixed pscr\lib\session\session::_one_way_encrypt(mixed key, mixed value)



* Visibility: **private**#### Arguments*key **mixed***value **mixed**
###closemixed pscr\lib\session\session::close()



* Visibility: **public**