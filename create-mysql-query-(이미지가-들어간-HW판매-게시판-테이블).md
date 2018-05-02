
create table bod_hw (                                             <br>
hw_no int unsigned not null primary key auto_increment,           <br>
hw_title varchar(100) not null,                                   <br>
hw_image text not null,                                           <br>
hw_iteminfo text not null,                                        <br>
hw_id varchar(20) not null,                                       <br>
hw_email varchar(30) not null,                                    <br>
hw_kakao varchar(20) not null,                                    <br>
hw_phone varchar(20) not null,                                    <br>
hw_name varchar(20) not null,                                     <br>
hw_like int unsigned not null default 0,                          <br>
hw_hit int unsigned not null default 0,                 <br>
hw_date datetime not null                           <br>
);

<hr>
create table comment_hw(<br>
co_no int unsigned not null primary key auto_increment,<br>
hw_no int unsigned not null,<br>
co_order int unsigned default 0,<br>
co_content text not null,<br>
co_id varchar(20) not null,<br>
co_date datetime not null<br>
);<br>

<hr>
create table like( <br>
num int unsigned not null primary key auto_increment, <br>
id varchar(20) not null, <br>
hw_no int(10) not null default 0 <br>
 );<br>

<hr>
create table sale( <br>
num int unsigned not null primary key auto_increment, <br>
id varchar(20) not null, <br>
hw_no int(10) not null default 0,<br>
price int(20) not null,<br>
process int(5) not null,<br>
date datetime not null<br>
);

<hr>
create table user_profile( <br>
id varchar(20) primary key  not null, <br>
profile_img_str text,<br>
nickname varchar(20) not null,<br>
userAge varchar(20),<br>
kind_sex varchar(20),<br>
kind_user varchar(5),<br>
experience varchar(20),<br>
list varchar(50),<br>
place text,<br>
address text,<br>
checked_designer int(10) default 0<br>
);