virtualenv E++

source ./bin/activate

git clone https://github.com/odsj/docker-starter.git

cd /home/tandem6/PROJECT/E++/docker-starter/dockerStarter/requirement

pip install -r requirement.txt

bower install

cd /home/tandem6/PROJECT/E++/docker-starter

python server.py

HTTP ADDRESS : ~/PROJECT/E++/docker-starter/dockerStarter/controller
ROUTE : journalWeb.py

    return render_template('dockerStarter/backups.html',
                           user = user,
                           backupInfos = backupInfos) #[('1','2','3','4')]
'dockerStarter/backups.html' --> HTML
backupInfos = backupInfos --> Send Info

Html Source : ~/PROJECT/E++/docker-starter/dockerStarter/templates

	{% for item in backupInfos %}
            <tr>
                <td>{{item.0}}</td>
                <td>{{item.1}}</td>
                <td>{{item.2}}</td>
                <td>{{item.3}}</td>
                <td>{{item.4}}</td>
                <td>{{item.5}}</td>
                <td>{{item.6}}</td>
                <td>{{item.7}}</td>
            </tr>
            {% endfor %}


