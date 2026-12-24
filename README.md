# Star Social

[Explore the interactive preview](https://heba-afouri.github.io/galaxy-social-media/) · [Django project](simplesocial/) · [Templates](templates/)

Members create communities called **Galaxies**, join discussions and publish posts. The Django project separates accounts, group membership and posts into three apps.

| Start here | What to inspect |
| --- | --- |
| [accounts](accounts/) | User accounts and authentication |
| [groups](groups/) | Communities and membership |
| [posts](posts/) | Posts shared with a group |

## Try the preview

Open Photography, join the galaxy and publish a post. Create a second galaxy and switch between them to see each discussion separately.

GitHub Pages serves [a standalone preview](docs/index.html) with sample data. Posts stay in memory and disappear on refresh. The preview does not connect to Django or create accounts.

## Run Django locally

From the repository root, use a Python virtual environment and review the [project settings](simplesocial/settings.py) for local configuration before running migrations.

~~~sh
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
~~~
