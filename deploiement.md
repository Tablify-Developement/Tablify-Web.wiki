# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

<html><head></head><body><h1>Rapport de Déploiement - Tablify</h1>
<h2>1. Choix du serveur d'hébergement (Hostinger)</h2>
<h3>Configuration du serveur choisi</h3>
<p><strong>Fournisseur :</strong> Hostinger VPS</p>
<ul>
<li><strong>Plan :</strong> VPS 2</li>
<li><strong>CPU :</strong> 2 vCores</li>
<li><strong>RAM :</strong> 8 GB DDR4</li>
<li><strong>Stockage :</strong> 100 GB SSD NVMe</li>
<li><strong>Bande passante :</strong> 1000 Mbps (illimitée)</li>
<li><strong>OS :</strong> Ubuntu 22.04 LTS / Debian 11</li>
<li><strong>Localisation :</strong> Europe (Amsterdam/Londres)</li>
</ul>
<h3>Justification du choix Hostinger</h3>
<h4>1. <strong>Rapport qualité-prix exceptionnel</strong></h4>
<ul>
<li><strong>Coût :</strong> 8.99€/mois (avec promotion souvent disponible à 4.49€/mois)</li>
<li><strong>Performance :</strong> 8 GB RAM pour seulement ~9€/mois vs 15-25€ chez la concurrence</li>
<li><strong>Stockage :</strong> SSD NVMe 3x plus rapide que les SSD classiques</li>
</ul>
<h4>2. <strong>Configuration matérielle adaptée</strong></h4>
<ul>
<li><strong>8 GB RAM :</strong> Largement suffisant pour Docker + PostgreSQL + Next.js + Express</li>
<li><strong>2 vCores :</strong> Intel/AMD dernière génération, performances optimales</li>
<li><strong>100 GB SSD NVMe :</strong> Vitesse d'I/O exceptionnelle pour la base de données</li>
<li><strong>Réseau 1Gbps :</strong> Latence faible, idéal pour applications web</li>
</ul>
<h4>3. <strong>Garanties et fiabilité</strong></h4>
<ul>
<li><strong>SLA :</strong> 99.9% de disponibilité garantie</li>
<li><strong>Uptime :</strong> Historique prouvé de &gt;99.95%</li>
<li><strong>Support :</strong> 24/7/365 via chat en français</li>
<li><strong>Infrastructure :</strong> Datacenters Tier-3, redondance complète</li>
<li><strong>Sauvegardes :</strong> Snapshots automatiques hebdomadaires inclus</li>
</ul>
<h4>4. <strong>Avantages techniques</strong></h4>
<ul>
<li><strong>IPv4 dédiée :</strong> Incluse sans frais supplémentaires</li>
<li><strong>Panel de gestion :</strong> hPanel intuitif + accès SSH complet</li>
<li><strong>Sécurité :</strong> Firewall inclus, protection DDoS</li>
<li><strong>Monitoring :</strong> Surveillance 24/7 des performances</li>
</ul>
<h4>5. <strong>Support et documentation</strong></h4>
<ul>
<li><strong>Documentation :</strong> Guides détaillés en français</li>
<li><strong>Communauté :</strong> Forum actif et tutorials</li>
<li><strong>Migration :</strong> Assistance gratuite pour migration</li>
<li><strong>Remboursement :</strong> 30 jours satisfait ou remboursé</li>
</ul>
<h3>Comparaison avec les alternatives</h3>

Critère | Hostinger VPS 2 | DigitalOcean | AWS EC2 t3.medium | OVH VPS SSD 3
-- | -- | -- | -- | --
RAM | 8 GB | 4 GB | 4 GB | 8 GB
CPU | 2 vCores | 2 vCPUs | 2 vCPUs | 2 vCores
Stockage | 100 GB NVMe | 80 GB SSD | 30 GB SSD | 160 GB SSD
Prix/mois | 8.99€ | 24$ (~22€) | 35$ (~32€) | 11.99€
Support FR | ✅ 24/7 | ❌ EN uniquement | ❌ EN uniquement | ✅ 24/7
Bande passante | Illimitée 1Gbps | 4 TB inclus | Payant | 500 Mbps
Setup | 5 min | 10 min | 30 min | 10 min


<h3>Conclusion du choix</h3>
<p>Hostinger offre le <strong>meilleur rapport performance/prix</strong> pour notre application, avec une configuration largement suffisante (8GB RAM vs 4GB minimum requis) et un support francophone de qualité.</p>
<hr>
<h2>2. Technique de déploiement</h2>
<h3>2.1 Schéma d'architecture</h3>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│                        INTERNET                             │
│                     (Utilisateurs)                         │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      │ HTTPS (443) / HTTP (80)
                      │
┌─────────────────────▼───────────────────────────────────────┐
│                  HOSTINGER VPS                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │               NGINX REVERSE PROXY                      ││
│  │  • SSL Termination (Let's Encrypt)                    ││
│  │  • Load Balancing                                     ││
│  │  • Gzip Compression                                   ││
│  │  • Rate Limiting                                      ││
│  └─────────────────┬───────────────────────────────────────┘│
│                    │                                        │
│  ┌─────────────────▼───────────────────────────────────────┐│
│  │                DOCKER NETWORK                          ││
│  │                                                        ││
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     ││
│  │  │  Frontend   │  │   Backend   │  │ PostgreSQL  │     ││
│  │  │  Next.js    │  │  Express.js │  │     15      │     ││
│  │  │   :3000     │◄─┤    :3001    │◄─┤   :5432     │     ││
│  │  │             │  │             │  │             │     ││
│  │  └─────────────┘  └─────────────┘  └─────────────┘     ││
│  │                                                        ││
│  │  ┌─────────────────────────────────────────────────────┐││
│  │  │                   VOLUMES                           │││
│  │  │  • postgres_data (Base de données)                 │││
│  │  │  • backend_uploads (Fichiers uploadés)             │││
│  │  └─────────────────────────────────────────────────────┘││
│  └────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
</code></pre>
<h3>2.2 Méthodologie de déploiement</h3>
<h4><strong>Type de déploiement :</strong> Déploiement manuel avec scripts d'automatisation</h4>
<h4><strong>Workflow de développement :</strong></h4>
<pre><code>Développement Local → GitHub → Serveur de Production
     ↓                  ↓              ↓
• Tests unitaires   • Git push    • Git pull
• Docker local      • CI checks   • Docker rebuild
• Hot reload        • Code review • Restart services
</code></pre>
<h4><strong>Étapes détaillées :</strong></h4>
<ol>
<li>
<p><strong>Phase de développement</strong></p>
<pre><code class="language-bash"># Développement en local avec hot reload
npm run dev
# Tests avec Docker
docker-compose up
</code></pre>
</li>
<li>
<p><strong>Validation et commit</strong></p>
<pre><code class="language-bash"># Tests avant commit
npm run test
npm run build

# Commit et push
git add .
git commit -m "feat: nouvelle fonctionnalité"
git push origin main
</code></pre>
</li>
<li>
<p><strong>Déploiement sur production</strong></p>
<pre><code class="language-bash"># Connexion au serveur
ssh deploy@votre-serveur-hostinger.com

# Mise à jour du code
cd ~/tablify
git pull origin main

# Déploiement avec zero-downtime
./deploy.sh
</code></pre>
</li>
</ol>
<h3>2.3 Fréquence et planification</h3>
<ul>
<li><strong>Nouvelles fonctionnalités :</strong> Déploiement manuel après validation</li>
<li><strong>Corrections de bugs :</strong> Déploiement immédiat (hotfix)</li>
<li><strong>Mises à jour de sécurité :</strong> Déploiement planifié le dimanche soir</li>
<li><strong>Maintenance système :</strong> 1ère semaine de chaque mois</li>
</ul>
<h3>2.4 Outils et technologies utilisés</h3>
<h4><strong>Conteneurisation</strong></h4>
<ul>
<li><strong>Docker</strong> 24.0+ : Isolation des services et portabilité</li>
<li><strong>Docker Compose</strong> : Orchestration multi-conteneurs</li>
<li><strong>Docker Networks</strong> : Isolation réseau sécurisée</li>
</ul>
<h4><strong>Serveur Web et Proxy</strong></h4>
<ul>
<li><strong>Nginx</strong> 1.22+ : Reverse proxy haute performance</li>
<li><strong>Let's Encrypt</strong> : Certificats SSL automatiques et gratuits</li>
<li><strong>Certbot</strong> : Gestion automatique des certificats</li>
</ul>
<h4><strong>Base de données</strong></h4>
<ul>
<li><strong>PostgreSQL 15</strong> : Base de données relationnelle robuste</li>
<li><strong>Docker Volumes</strong> : Persistance des données garantie</li>
</ul>
<h4><strong>Monitoring et Maintenance</strong></h4>
<ul>
<li><strong>UFW</strong> : Firewall simplifié pour sécuriser les ports</li>
<li><strong>Logrotate</strong> : Rotation automatique des logs</li>
<li><strong>Cron</strong> : Tâches automatisées (sauvegardes, maintenance)</li>
</ul>
<h3>2.5 Automatisation mise en place</h3>
<h4><strong>Scripts d'automatisation développés :</strong></h4>
<ol>
<li>
<p><strong>Script de déploiement (<code>deploy.sh</code>)</strong></p>
<pre><code class="language-bash">#!/bin/bash
# Déploiement zero-downtime
echo "🚀 Démarrage du déploiement..."
git pull origin main
docker-compose -f docker-compose.prod.yml build
docker-compose -f docker-compose.prod.yml up -d
echo "✅ Déploiement terminé!"
</code></pre>
</li>
<li>
<p><strong>Sauvegarde automatique quotidienne</strong></p>
<pre><code class="language-bash"># Cron job : 0 2 * * *
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
docker exec tablify-postgres pg_dump -U tablify_user tablify &gt; /backup/db_$DATE.sql
# Nettoyage des sauvegardes &gt; 7 jours
find /backup -name "db_*.sql" -mtime +7 -delete
</code></pre>
</li>
<li>
<p><strong>Monitoring de santé</strong></p>
<pre><code class="language-bash"># Vérification toutes les 5 minutes
#!/bin/bash
if ! curl -f http://localhost:3000/health; then
    docker-compose -f docker-compose.prod.yml restart
    echo "Application redémarrée automatiquement" | mail admin@domain.com
fi
</code></pre>
</li>
</ol>
<h4><strong>Automatisations système :</strong></h4>
<ul>
<li>✅ <strong>Restart automatique</strong> : Policy Docker "unless-stopped"</li>
<li>✅ <strong>Renouvellement SSL</strong> : Certbot automatique</li>
<li>✅ <strong>Rotation des logs</strong> : Logrotate configuré</li>
<li>✅ <strong>Sauvegardes</strong> : Script cron quotidien</li>
<li>✅ <strong>Updates système</strong> : Unattended-upgrades pour sécurité</li>
</ul>
<h4><strong>Futures automatisations prévues :</strong></h4>
<ul>
<li>🔄 <strong>GitHub Actions</strong> : CI/CD automatique sur push</li>
<li>🔄 <strong>Monitoring avancé</strong> : Prometheus + Grafana</li>
<li>🔄 <strong>Tests automatisés</strong> : Pipeline de tests intégrée</li>
<li>🔄 <strong>Notifications</strong> : Slack/Discord pour alerts</li>
</ul>
<hr>
<h2>3. Déploiement - Commandes simples</h2>
<h3>3.1 Installation initiale (à faire une seule fois)</h3>
<pre><code class="language-bash"># Connexion au serveur Hostinger
ssh root@votre-ip-hostinger

# Mise à jour du système
apt update &amp;&amp; apt upgrade -y

# Installation de Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
systemctl start docker
systemctl enable docker

# Installation de Nginx
apt install nginx -y
systemctl start nginx
systemctl enable nginx

# Installation de Certbot pour SSL
apt install certbot python3-certbot-nginx -y

# Configuration du firewall
ufw allow 22,80,443/tcp
ufw enable

# Création utilisateur deploy
adduser deploy
usermod -aG docker,sudo deploy
</code></pre>
<h3>3.2 Déploiement de l'application</h3>
<pre><code class="language-bash"># Connexion avec l'utilisateur deploy
ssh deploy@votre-ip-hostinger

# Clonage du repository
git clone https://github.com/votre-username/tablify.git
cd tablify

# Configuration des variables d'environnement
nano .env
# Ajouter vos variables (DB, JWT secrets, etc.)

# Construction et démarrage des containers
docker compose -f docker-compose.prod.yml up -d --build

# Configuration Nginx
sudo nano /etc/nginx/sites-available/tablify
# Coller la configuration Nginx

sudo ln -s /etc/nginx/sites-available/tablify /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
</code></pre>
<h3>3.3 Configuration SSL HTTPS</h3>
<pre><code class="language-bash"># Obtention du certificat SSL Let's Encrypt
sudo certbot --nginx -d votre-domaine.com

# Test du renouvellement automatique
sudo certbot renew --dry-run
</code></pre>
<h3>3.4 Commandes de mise à jour (déploiement régulier)</h3>
<pre><code class="language-bash"># Connexion au serveur
ssh deploy@votre-ip-hostinger

# Navigation vers le projet
cd ~/tablify

# Mise à jour du code
git pull origin main

# Redémarrage avec la nouvelle version
docker compose -f docker-compose.prod.yml down
docker compose -f docker-compose.prod.yml up -d --build

# Vérification du statut
docker compose -f docker-compose.prod.yml ps
</code></pre>
<h3>3.5 Commandes de monitoring essentielles</h3>
<pre><code class="language-bash"># Vérifier l'état des services
docker compose -f docker-compose.prod.yml ps

# Voir les logs en temps réel
docker compose -f docker-compose.prod.yml logs -f

# Vérifier l'utilisation des ressources
docker stats

# Tester l'application
curl https://votre-domaine.com/api/health

# Vérifier le certificat SSL
openssl s_client -connect votre-domaine.com:443 -servername votre-domaine.com
</code></pre>
<h3>3.6 Script de déploiement automatisé (optionnel)</h3>
<pre><code class="language-bash"># Création du script de déploiement rapide
nano ~/deploy.sh

#!/bin/bash
echo "🚀 Début du déploiement Tablify..."
cd ~/tablify
git pull origin main
docker compose -f docker-compose.prod.yml down
docker compose -f docker-compose.prod.yml up -d --build
echo "✅ Déploiement terminé! Application disponible sur https://votre-domaine.com"

# Rendre le script exécutable
chmod +x ~/deploy.sh

# Utilisation future en une seule commande
./deploy.sh
</code></pre>
<h3>3.7 Commandes de maintenance</h3>
<pre><code class="language-bash"># Sauvegarde manuelle de la base de données
docker exec tablify-postgres pg_dump -U tablify_user tablify &gt; backup_$(date +%Y%m%d).sql

# Nettoyage des images Docker inutilisées
docker system prune -a

# Redémarrage complet en cas de problème
docker compose -f docker-compose.prod.yml restart

# Mise à jour des certificats SSL
sudo certbot renew
</code></pre>
<hr>
<h2>Résumé des avantages de cette solution</h2>
<p>✅ <strong>Performance</strong> : 8GB RAM Hostinger vs 4GB concurrence<br>
✅ <strong>Prix</strong> : 8.99€/mois vs 20-35€ ailleurs<br>
✅ <strong>Simplicité</strong> : Déploiement en 5 commandes<br>
✅ <strong>Sécurité</strong> : HTTPS automatique + Firewall<br>
✅ <strong>Fiabilité</strong> : 99.9% uptime garanti<br>
✅ <strong>Support</strong> : 24/7 en français<br>
✅ <strong>Évolutivité</strong> : Upgrade facile si besoin</p>
<p>Cette solution offre un excellent équilibre entre <strong>performance</strong>, <strong>coût</strong> et <strong>simplicité de gestion</strong> pour le déploiement de Tablify.</p></body></html>


