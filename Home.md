Welcome to the ukuApp wiki!

## DB Domain Design
   ### Agreement Table
   * **AggrementName**: > _rental_agreement | membership_agreement | etc_
   * Description: > _"this is agreement detail for rental" | "this is agreement detail for membership"_

   ### Activity Table
   * **ActivityName**: Activity1 | Activity2 
   * Activity Description: > _“0元租琴” | “加入外联社” _
   * StartDate： > _1Jan2018 | 20Dec2017 _
   * EndDate: > _30Jan2018 | 25Dec2017_
   * Status: > _TRUE(active) | FALSE(in-active)_
   * AggrementName _(either 1 from agreement table)_ > _rental_agreement | membership_agreement
   * SignupInfo_ToBeDisplay_(column list from SignupInfo Table): > Name,PhoneNum,Address,Product,Remark | Name,PhoneNum, Remark_
   
   ### ActivitySignupMapping table (one-to-many)
   * ActivityName> _(either from Activity table)_
   * Signup> _(either from SignupInfo table)_

   ### Product Table
   * Name: > _UK-200S | SC-C | UK-300K | etc_
   * Description: > _"桃花心木23寸uku" | “沙比利21寸” | "相思木26寸" | etc_

   ### ProductActivityMapping Table
   * ActivityName _(either one from Activity Table): > Activity1 | Activity2_
   * ProductList _(those from Product Table, could be many): > UK-200S, SC-C | UK-200S, UK-300K_

   ### SignupInfo Table
   * Name (mandatory)
   * PhoneNum (mandatory)
   * Address (mandatory?) 
   * School (mandatory when it be chosen to be display?)
   * ID (StaffNum, SchoolNum..etc)(mandatory when it be chosen to be display?)
   * Product (Either one from Product Table and mandatory when it be chosen to be display)
   * Remark (Optional)

## Status
`https://github.com/abigail830/ukuApp/blob/master/ukuApp/ukuApp/models.py`

Command:  
   * python manage.py makemigrations ukuApp
   * python manage.py migrate

Error for 2nd command:
> ValueError: Cannot alter field ukuApp.Activity.agreement into ukuApp.Activity.agreement - they do not properly define db_type (are you using a badly-written custom field?)

