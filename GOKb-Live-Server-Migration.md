# users (from Mysql)

Set up a data file called users.sql

    select id,
       account_expired+0 expired,
       account_locked+0 locked,
       enabled+0 enabled,
       password,
       password_expired+0 expired,
       username,
       display_name,
       email,
       default_page_size,
       r1.rdv_value show_info_icon,
       r2.rdv_value show_quick_view,
       kbc_name,
       adm_r.authority
    from user left outer join kbcomponent on (org_id = kbc_id)
          left outer join refdata_value as r1 on (show_info_icon_id = r1.rdv_id)
          left outer join refdata_value as r2 on (show_quick_view_id = r2.rdv_id)
          left outer join user_role as adm_ur on (user.id = adm_ur.user_id)
          left outer join role as adm_r on ( adm_ur.role_id = adm_r.role_id and adm_r.authority='ROLE_ADMIN')

and run

    mysql -u gokb -pPPh7WfYqEsdK gokbLive < ./users.sql > users.tsv

To generate a tsv of the users in the current system. N.B. this file does not contain passwords but it does contain hashed passwords - which can be used to brute force (or rainbow table) attack weak passwords. Care should be taken not to loose this file - and delete it as soon as you are done with it.

Take the .tsv and run it through the user import process - tba
    
