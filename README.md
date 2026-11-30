# Kestrel Freight Lab (CodeRed)

A self-contained penetration-testing training environment: a fictional road
freight company, "Kestrel Freight Pvt. Ltd.", with a website, CRM database,
FTP file server, mail server and a browser-based attacker terminal, plus a
guided Show me / Try me track page. All company data is invented; flags are
fictional training artifacts in the form CODERED{...}.

## Deploy (srv2222238)

    git clone https://github.com/mayurprasad20/kestrel-freight-lab.git
    cd kestrel-freight-lab
    sh install.sh

`install.sh` embeds the full lab tree, extracts it, and runs docker compose.
Guides page lands on host port 8083, the attack terminal on 8084. The lab
network (172.30.0.0/24) is internal-only: lab containers have no internet
egress. Total memory cap is about 750 MB so it coexists with DVWA, Juice
Shop and the simulators on the same host.
