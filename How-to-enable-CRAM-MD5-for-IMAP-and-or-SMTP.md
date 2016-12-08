Since **v1.10.1.123** RainLoop also supports **CRAM-MD5** as an authentication method.
This can be used for both **IMAP** as well as **SMTP**. 

It's still marked as experimental, but it seems to be working ok.

Enable **CRAM-MD5** authentication method as followed:

1. Locate **application.ini** file in your **data** folder

2. Open this file

3. Under section **[labs]** you find the following 4 settings:
    - **imap_use_auth_plain = On**
    - **imap_use_auth_cram_md5 = Off**
    - **smtp_use_auth_plain = On**
    - **smtp_use_auth_cram_md5 = Off**

4. Make the appropriate changes & save the file

5. Test & make sure it's working


