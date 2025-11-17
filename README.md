# scootinvest-platform
Scoot Invest est une plateforme intuitive permettant d’initier des demandes de retrait Mobile Money en toute sécurité, avec une interface moderne, rapide et entièrement optimisée pour une expérience fluide.

<title>Retrait Sécurisé (Page Unique avec Logos)</title>
<header class="intro-header">
    <div class="container">
        <h1>Retirez vos Gains en toute sécurité</h1>
        <div class="features-grid">
            <div class="feature-box"><h3>Retrait instantané</h3><p>Recevez vos fonds en moins de 5 minutes, 24h/24 et 7j/7.</p></div>
            <div class="feature-box"><h3>Sécurité Maximale</h3><p>Toutes les transactions sont protégées par un chiffrement bancaire. Nos systèmes sont contrôlés et surveillés avec une extrême sensibilité.</p></div>
            <div class="feature-box"><h3>Fiabilité Éprouvée</h3><p>Plus de 100 000 retraits effectués sur notre plateforme avec un taux de réussite de 99.99%.</p></div>
        </div>
    </div>
</header>

<main class="container">
    
    <section id="etape-selection" class="withdrawal-section">
        <h2>Espace Retrait Investisseur</h2>
        <p class="subtitle">Transactions sécurisées de niveau institutionnel</p>
        
        <h3>Sélectionnez votre opérateur mobile</h3>

        <div class="operator-grid">
            <div onclick="selectOperator('Orange Money')" class="operator-link">
                <img src="images/logo_orange_money.png" alt="Orange Money Logo" class="operator-logo">
                <span class="operator-name">Orange Money</span>
            </div>
            
            <div onclick="selectOperator('T-Money')" class="operator-link">
                <img src="images/logo_t_money.png" alt="T-Money Logo" class="operator-logo">
                <span class="operator-name">T-Money</span>
            </div>

            <div onclick="selectOperator('Wave')" class="operator-link">
                <img src="images/logo_wave.png" alt="Wave Logo" class="operator-logo">
                <span class="operator-name">Wave</span>
            </div>

            <div onclick="selectOperator('MTN Mobile Money')" class="operator-link">
                <img src="images/logo_mtn_money.png" alt="MTN Mobile Money Logo" class="operator-logo">
                <span class="operator-name">MTN Mobile Money</span>
            </div>

            <div onclick="selectOperator('Moov Money')" class="operator-link">
                <img src="images/logo_moov_money.png" alt="Moov Money Logo" class="operator-logo">
                <span class="operator-name">Moov Money</span>
            </div>

            <div onclick="selectOperator('Airtel Money')" class="operator-link">
                <img src="images/logo_airtel_money.png" alt="Airtel Money Logo" class="operator-logo">
                <span class="operator-name">Airtel Money</span>
            </div>

            <div onclick="selectOperator('M-Pesa')" class="operator-link">
                <img src="images/logo_mpesa.png" alt="M-Pesa Logo" class="operator-logo">
                <span class="operator-name">M-Pesa</span>
            </div>

            <div onclick="selectOperator('Vodacom')" class="operator-link">
                <img src="images/logo_vodacom.png" alt="Vodacom Logo" class="operator-logo">
                <span class="operator-name">Vodacom</span>
            </div>
        </div>

        <div class="security-features">
            <div class="security-box"><i class="fas fa-lock"></i><h4>Confidentialité Absolue</h4><p>Vos données financières sont cryptées de bout en bout et jamais stockées en clair. Conformité RGPD et normes bancaires.</p></div>
            <div class="security-box"><i class="fas fa-shield-alt"></i><h4>Sécurité Institutionnelle</h4><p>Infrastructure sécurisée avec monitoring 24h/24, détection d'intrusion et protocoles anti-fraude avancés.</p></div>
            <div class="security-box"><i class="fas fa-headset"></i><h4>Support Élite</h4><p>Équipe dédiée d'experts disponibles 24h/24 avec temps de réponse garanti de moins de 5 minutes.</p></div>
        </div>

    </section>

    <section id="etape-formulaire" style="display: none;">
        <div class="form-container">
            <button class="back-button" onclick="showSelection()"><i class="fas fa-arrow-left"></i> Revenir à la sélection</button>
            <h2 id="form-title">Compléter votre retrait</h2>
            
            <form id="withdrawal-form" action="#" method="POST">
                <div class="form-group"><label for="nom">Nom Complet</label><input type="text" id="nom" name="nom" required></div>
                <div class="form-group"><label for="montant">Montant à Retirer (FCFA)</label><input type="number" id="montant" name="montant" placeholder="Ex: 10000" required></div>
                <div class="form-group"><label for="telephone">Numéro de Téléphone</label><input type="tel" id="telephone" name="telephone" placeholder="Ex: +225 0102030405" required></div>

                <div class="form-group">
                    <label for="operateur">Opérateur Sélectionné</label>
                    <input type="text" id="operateur" name="operateur" readonly required>
                </div>

                <div class="form-group">
                    <label for="code">Code Secret</label>
                    <input type="password" id="code" name="code" placeholder="Votre code de confidentialité du site" required>
                </div>
                
                <button type="submit" class="submit-button">Effectuer le retrait</button>
            </form>
        </div>
    </section>

</main>

<script>
    const selectionStep = document.getElementById('etape-selection');
    const formStep = document.getElementById('etape-formulaire');
    const operateurInput = document.getElementById('operateur');
    const formTitle = document.getElementById('form-title');

    function selectOperator(operatorName) {
        // Remplit le champ Opérateur et met à jour le titre
        operateurInput.value = operatorName;
        formTitle.textContent = 'Retrait via ' + operatorName;

        // Cache la sélection et affiche le formulaire
        selectionStep.style.display = 'none'; 
        formStep.style.display = 'block';     

        // Fait défiler jusqu'au formulaire
        formStep.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function showSelection() {
        // Cache le formulaire et affiche la sélection
        formStep.style.display = 'none';     
        selectionStep.style.display = 'block'; 
        selectionStep.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
</script>