The data will be stored in firebase's  Cloud Firestore DB which will allow us the  realtime fact we need,
the Data model In Cloud Firestore is collections and documents, the unit of storage is the document. A document is a lightweight record that contains fields, which map to values. Each document is identified by a name.Documents live in collections, which are simply containers for documents.
are collections and documents will be as followed:<br>
 ~volunteers<br>
  -v_1<br>
   user_name:Malky
   user_password:1234
   defult_city:lakewood
   current_location:922 Madison Ave Lakewood NJ
    professions:
    0:plumer
    1:flat-tire
   -v_2
   user_name:Bat-7
   user_password:12
   defult_city:lakewood
   current_location:44 Chicanos Dr Lakewood NJ
    professions:
    0:flat-tire

~neddys
  -n_1
   user_name:Riki
   user_password:333
   defult_city:lakewood
   current_location:44 Madison Ave Lakewood NJ
   -n_2
   user_name:Shira
   user_password:1256
   defult_city:lakewood
   current_location:1 Chicanos Dr Lakewood NJ
~calls
  -c_1
   call_id:123
   date:5/6/2017 12:43
   profession:flat-tire
   accepted_status:true
   v_username:bat-7
   n_username:Shira 







