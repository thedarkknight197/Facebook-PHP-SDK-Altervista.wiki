<h4>In questa pagina sarà spiegato come configurare la Facebook App che verrà usata dal nostro codice per richiedere le varie informazioni sull'utente che usa la nostra piattaforma a Facebook.</h4>

<ol>
<li>Accesso a <a href="https://developers.facebook.com/">Facebook Developer</a>, registrando un profilo da sviluppatore;</li>
<li>Creazione di una nuova App dall'apposito tab scegliendo il nome che sarà visualizzato agli utenti che ne richiedono l'utilizzo;</li>
<li>Spostarsi in Impostazioni > Di base;</li>
<li>Prendere nota dell'ID App e della Chiave Segreta (da sostituire nel file "config.php";</li>
<li>In domini app aggiungere il vostro sito web (vanno bene anche domini di terzo livello, ad esempio i "figli" di altervista, es. miodominio.altervista.org);</li>
<li>Cliccare su "Aggiungi piattaforma", "sito web" (nel caso stiate collegando un sito personale), e inserire l'url del sito nel quale sono presenti i file che inoltrano richieste a facebook;</li>
<li>In prodotti aggiungere "Facebook Login";</li>
<li>Saltare la fase di Avvio Rapido perchè contiene una mini guida su come usare javascript per usare l'autenticazione di Facebook (che a noi non interessa perchè vogliamo gestirla lato PHP);</li>
<li>In Prodotti > Facebook Login > Impostazioni, aggiungere in "URI di reindirizzamento OAuth validi" tutti i link che userete come callback dopo che l'utente avrà richiesto l'accesso con Facebook. Senza l'inserimento di questi link, visualizzerete a video un errore quando si cercherà di effettuare il login, poichè Facebook non rileverà il link che passerete dal file 'login.php' riga 5, come un url interno al dominio di vostra proprietà;</li>
</ol>

<h3>Ora la vostra App sul profilo Facebook Developer è correttamente configurata!</h3>
<p><a href="https://github.com/thedarkknight197/Facebook-PHP-SDK-Altervista/wiki">Torna alla Home della wiki</a></p>