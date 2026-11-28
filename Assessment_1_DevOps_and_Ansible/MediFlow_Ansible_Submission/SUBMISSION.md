# MediFlow DevOps case study and Ansible automation

Vanshika Bobade · PRN 202301040129

- [GitHub case-study branch and Ansible files](https://github.com/Vanshika6605/MedicalDeliveryPlatform/tree/mediflow-ansible-case-study/deploy/ansible)
- [Online demonstration, 6 minutes 7 seconds](https://github.com/Vanshika6605/MedicalDeliveryPlatform/blob/mediflow-ansible-case-study/deploy/ansible/demo/mediflow-ansible-demo.mp4)
- **Report** — `MediFlow_Ansible_Final_Report.pdf`
- **Automation** — `deploy/ansible/inventory.ini`, `site.yml`, Nginx template, and systemd unit
- **Execution evidence** — `deploy/ansible/evidence/` contains raw outputs, terminal excerpts, and screenshots
- **Offline video** — `deploy/ansible/demo/mediflow-ansible-demo.mp4` uses synthetic narration and includes a browser recording

The assessment deploys the existing MediFlow React web tier to Nginx on one Ubuntu WSL instance. The 28 November 2026 run passed five source-level tests, built the frontend, deployed successfully, and reported `changed=0` on the second Ansible run. The web health, homepage, sign-in route, and JavaScript checks succeeded. Live API features and persistent storage require the full stack.

To reproduce the lab, check out the GitHub branch and follow `deploy/ansible/README.md`.
