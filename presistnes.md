The data will be stored in firebase's  Cloud Firestore DB which will allow us the  realtime fact we need,
the Data model In Cloud Firestore is collections and documents, the unit of storage is the document. A document is a lightweight record that contains fields, which map to values. Each document is identified by a name.Documents live in collections, which are simply containers for documents.<br>

our collections(~) and documents(-) will be as followed:<br>

 ~volunteers<br>
   -v_1<br>
   user_name:Malky<br>
   user_password:1234<br>
   defult_city:lakewood<br>
   current_location:922 Madison Ave Lakewood NJ<br>
    professions:<br>
    0:plumer<br>
    1:flat-tire<br>
   -v_2<br>
   user_name:Bat-7<br>
   user_password:12<br>
   defult_city:lakewood<br>
   current_location:44 Chicanos Dr Lakewood NJ<br>
    professions:<br>
    0:flat-tire<br>

~neddys<br>
  -n_1<br>
   user_name:Riki<br>
   user_password:333<br>
   defult_city:lakewood<br>
   current_location:44 Madison Ave Lakewood NJ<br>
   -n_2<br>
   user_name:Shira<br>
   user_password:1256<br>
   defult_city:lakewood<br>
   current_location:1 Chicanos Dr Lakewood NJ<br>

~calls<br>
  -c_1<br>
   call_id:123<br>
   date:5/6/2017 12:43<br>
   profession:flat-tire<br>
   accepted_status:true<br>
   v_username:bat-7<br>
   n_username:Shira <br>







