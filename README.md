# Czółko Online

Statyczna gra (host przeglądarki jest serwerem pokoju). Działa na Netlify/Vercel/GitHub Pages.

## Wdrożenie

1. Wgraj cały folder projektu na hosting statyczny (HTTPS wymagane – kamera i WebRTC).
2. Upewnij się, że pliki `.js` są serwowane jako JavaScript (domyślnie na Netlify/Vercel/GitHub Pages).
3. Udostępnij link z parametrem `?room=KOD`.

## Sieć (WebRTC)

Gra używa PeerJS (sygnałowanie) + STUN/TURN (przechodzenie przez NAT). Domyślnie używa publicznego sygnałowania PeerJS i publicznego TURN `turn.anyfirewall.com`.

Dla w pełni niezawodnego działania dla wszystkich użytkowników (szczególnie sieci mobilne/symetryczny NAT) zalecane:

- Własny serwer PeerJS (https://github.com/peers/peerjs-server) na Render/Railway/Fly.
- Własne konto TURN (Metered/Twilio/Cloudflare) z własnymi danymi.

Nadpisanie bez zmiany kodu: utwórz plik `config.js` i dodaj przed `app.js` w `index.html`:

```html
<script>
  window.CZOLKO_SIGNALING = { host: 'twoj-peer-server.pl', port: 443, path: '/', secure: true };
  window.CZOLKO_ICE = [
    { urls: 'stun:stun.l.google.com:19302' },
    { urls: 'turn:twoj-turn.pl:443?transport=tcp', username: 'user', credential: 'pass' }
  ];
</script>
```

## Uwagi

- Host musi trzymać kartę gry otwartą; zamknięcie karty kończy pokój.
- HTTPS jest wymagane do kamery i WebRTC.