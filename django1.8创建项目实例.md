##创建django项目
    $ django-admin startproject mysite
##配置settings.py 
###配置mysql：
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.mysql',
            'NAME': 'book',
            'USER': 'root',
            'PASSWORD': '',
            'HOST': '127.0.0.1',
            'PORT': '3306',
        }
    }
###配置INSTALLED_APPS（默认）
    INSTALLED_APPS = (
        'django.contrib.admin',
        'django.contrib.auth',
        'django.contrib.contenttypes',
        'django.contrib.sessions',
        'django.contrib.messages',
        'django.contrib.staticfiles',
    )
##根据INSTALLED_APPS创建django需要的数据库表
    $ python manage.py migrate
执行上述命令django会自动创建INSTALLED_APPS所需要的表（根据settings的配置）到数据库

##启动server
    $ python manage.py runserver
默认启动方式 访问地址http://120.0.0.1:8000

    $ python manage.py runserver 8080
指定端口号启动

    $ python manage.py runserver 0.0.0.0:8000
指定ip启动（用户其它用户访问）
##创建模型
###创建app
    $ python manage.py startapp polls
###在models.py创建模型
    class Question(models.Model):
        question_text = models.CharField(max_length=200)
        pub_date = models.DateTimeField('date published')


    class Choice(models.Model):
        question = models.ForeignKey(Question)
        choice_text = models.CharField(max_length=200)
        votes = models.IntegerField(default=0)
###将polls添加到INSTALLED_APPS
    INSTALLED_APPS = (
        'django.contrib.admin',
        'django.contrib.auth',
        'django.contrib.contenttypes',
        'django.contrib.sessions',
        'django.contrib.messages',
        'django.contrib.staticfiles',
        'polls',
    )
###为指定app生成migrations
    $ python manage.py makemigrations polls
此命令告诉django我的model发生变化，django会重新生成文件到 polls/migrations/0001_initial.py 以后每次修改model都会生成对应的文件
###生成sql
    $ python manage.py sqlmigrate polls 0001
此命令会生成model对应的数据库创建sql
结果如下：

    BEGIN;
    CREATE TABLE `polls_choice` (`id` integer AUTO_INCREMENT NOT NULL PRIMARY KEY, `choice_text` varchar(200) NOT NULL, `votes` integer NOT NULL);
    CREATE TABLE `polls_question` (`id` integer AUTO_INCREMENT NOT NULL PRIMARY KEY, `question_text` varchar(200) NOT NULL, `pub_date` datetime(6) NOT NULL);
    ALTER TABLE `polls_choice` ADD COLUMN `question_id` integer NOT NULL;
    ALTER TABLE `polls_choice` ALTER COLUMN `question_id` DROP DEFAULT;
    CREATE INDEX `polls_choice_7aa0f6ee` ON `polls_choice` (`question_id`);
    ALTER TABLE `polls_choice` ADD CONSTRAINT `polls_choice_question_id_246c99a640fbbd72_fk_polls_question_id` FOREIGN KEY (`question_id`) REFERENCES `polls_question` (`id`);

    COMMIT;
###在数据库中创建对应的表
    $ python manage.py migrate
在数据库中创建对应的表，django会自动执行上面生成的sql
###修改model的三个步骤
Change your models (in models.py).

Run python manage.py makemigrations to create migrations for those changes

Run python manage.py migrate to apply those changes to the database.
###python shell 在当前项目进行测试
    $ python manage.py shell
