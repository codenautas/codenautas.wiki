## setear a mano el nombre del proyecto

```sh
export nombre_raya="nombre_compuesto"  
export gitrepo="github"
export nombre_dir=${nombre_raya//_/-}
sudo ls -cal 
```

## traer paquete
```sh
sudo mkdir /opt/npm/$nombre_dir/
sudo chown -R $USER /opt/npm/$nombre_dir/
cd /opt/npm/$nombre_dir/
git clone https://$gitrepo.com/codenautas/$nombre_dir.git
```

## crear el local-config, ponerle como mínimo una clave nueva y rara a la base de datos (n0 r4r4 4s1!)
```sh
nano local-config.yaml
```


echo do your stuf!
```sh
# npm start -- --dump-db
# sudo -u postgres psql < local-db-dump-create-db.sql
# npm start -- --dump-db
# sudo -u postgres psql ${nombre_raya}_db < local-db-dump.sql
mkdir local-install
nano local-install/$nombre_dir.service
echo See bellow!
sudo ln -s /opt/npm/$nombre_dir/local-install/$nombre_dir.service /etc/systemd/system

sudo useradd -m ${nombre_raya}_user
sudo chown -R ${nombre_raya}_user .
sudo chgrp -R runner .
sudo chmod -R g-w,u+wr,o-wr .

sudo systemctl enable $nombre_dir.service
sudo systemctl start $nombre_dir.service
```