
create table bod_hw (
hw_no int unsigned not null primary key auto_increment, <br>
hw_title varchar(100) not null,
hw_image text not null,
hw_iteminfo text not null,
hw_id varchar(20) not null,
hw_email varchar(30) not null,
hw_kakao varchar(20) not null,
hw_phone varchar(20) not null,
hw_name varchar(20) not null,
hw_like int unsigned not null default 0,
hw_hit int unsigned not null default 0,
hw_date datetime not null
);