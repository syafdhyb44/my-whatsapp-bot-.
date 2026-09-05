const { default: makeWASocket, useMultiFileAuthState, delay } = require('@whiskeysockets/baileys');
const YTDLP = require('yt-dlp-wrap').default;
const fs = require('fs');
const path = require('path');

// ط¶ط¹ ط±ظ‚ظ…ظƒ ظ‡ظ†ط§ ط¨ط§ظ„طµظٹط؛ط© ط§ظ„ط¯ظˆظ„ظٹط© ط¨ط¯ظˆظ† (+) ظ…ط«ط§ظ„: 9677XXXXXXX
const phoneNumber = "967717311875";

let ytDlp;
try {
  ytDlp = new YTDLP();
} catch (e) {
  console.error('ط®ط·ط£: ظ„ظ… ط£طھظ…ظƒظ† ظ…ظ† طھظ‡ظٹط¦ط© yt-dlp. طھط£ظƒط¯ ظ…ظ† طھط«ط¨ظٹطھ yt-dlp (pip install yt-dlp) ط£ظˆ طھط«ط¨ظٹطھ ط§ظ„ط­ط²ظ…ط© ط§ظ„ظ…ظ†ط§ط³ط¨ط© ط¹ظ„ظ‰ ط§ظ„ظ†ط¸ط§ظ….');
  process.exit(1);
}

async function startBot() {
  const { state, saveCreds } = await useMultiFileAuthState('auth_info');

  const sock = makeWASocket({
    auth: state,
    printQRInTerminal: false
  });

  sock.ev.on('creds.update', saveCreds);

  // طھط­ظ‚ظ‚ ظ…ظ† ط§ظ„طھط³ط¬ظٹظ„ ط¹ط¨ط± state (ظ„ظٹط³ sock)
  if (!state?.creds?.registered) {
    await delay(2000);
    try {
      if (typeof sock.requestPairingCode === 'function') {
        const code = await sock.requestPairingCode(phoneNumber);
        console.log(`\n====================================`);
        console.log(`ًں”‘ ط±ظ…ط² ط§ظ„ط§ظ‚طھط±ط§ظ† ط§ظ„ط®ط§طµ ط¨ظƒ ظ‡ظˆ: ${code}`);
        console.log(`====================================\n`);
      } else {
        console.log('ظ…ط¹ظ„ظˆظ…ط©: ط¯ط§ظ„ط© ط·ظ„ط¨ ط±ظ…ط² ط§ظ„ط§ظ‚طھط±ط§ظ† ط؛ظٹط± ظ…طھط§ط­ط© ظپظٹ ظ‡ط°ظ‡ ظ†ط³ط®ط© ط§ظ„ظ…ظƒطھط¨ط© â€” ط§طھط¨ط¹ ط·ط±ظٹظ‚ط© طھط³ط¬ظٹظ„ ط§ظ„ط¯ط®ظˆظ„ ط¨ط§ظ„ظ€ QR ط§ظ„ظ…طھط§ط­ط©.');
      }
    } catch (err) {
      console.log("ط­ط¯ط« ط®ط·ط£ ظپظٹ ط·ظ„ط¨ ط§ظ„ط±ظ…ط²طŒ طھط£ظƒظ‘ط¯ ظ…ظ† طµط­ط© ط§ظ„ط±ظ‚ظ… ظˆظˆط§ط¬ظ‡ط© ط§ظ„ظ…ظƒطھط¨ط©:", err.message || err);
    }
  }

  sock.ev.on('messages.upsert', async ({ messages, type }) => {
    if (type !== 'notify') return;
    const msg = messages[0];
    if (!msg?.message || msg.key.fromMe) return;

    const text = (msg.message.conversation || msg.message.extendedTextMessage?.text || "").trim();
    const from = msg.key.remoteJid;
    const url = text.split(/\s+/)[0];

    if (!url) return;

    if (url.includes('youtube.com/') || url.includes('youtu.be/')) {
      const lower = text.toLowerCase();
      const isAudioOnly = lower.includes('طµظˆطھ') || lower.includes('audio') || lower.includes('mp3');

      await sock.sendMessage(from, { text: isAudioOnly ? 'âڈ³ ط¬ط§ط±ظٹ طھط­ظ…ظٹظ„ ط§ظ„طµظˆطھ...' : 'âڈ³ ط¬ط§ط±ظٹ طھط­ظ…ظٹظ„ ط§ظ„ظپظٹط¯ظٹظˆ...' });

      const timestamp = Date.now();
      // ط§ط³طھط®ط¯ظ… ظ‚ط§ظ„ط¨ ظ…ظ„ظپ ظ…ط¹ ظ„ط§ط­ظ‚ط© ظ…ط¹ط±ظˆظپط©
      const tmpBase = path.resolve(__dirname, `download_${timestamp}`);
      const audioOutput = `${tmpBase}.mp3`;
      const videoOutput = `${tmpBase}.mp4`;
      const outputFile = isAudioOnly ? audioOutput : videoOutput;

      try {
        // ط§ط®طھظٹط§ط± طµظٹط؛ط© ظٹط­ط§ظˆظ„ ط¥ط¨ظ‚ط§ط، ط§ظ„ط­ط¬ظ… ط£ظ‚ظ„ ظ…ظ† ~30MB
        if (isAudioOnly) {
          await ytDlp.execPromise([
            url,
            '-x',
            '--audio-format', 'mp3',
            '-o', outputFile
          ]);
        } else {
          // ظ†ط­ط§ظˆظ„ ط§ط®طھظٹط§ط± ط£ظپط¶ظ„ ظپظٹط¯ظٹظˆ+طµظˆطھ ط¨ط­ط¬ظ… ظ…ط­ط¯ظˆط¯طŒ ظˆظ†ط³ظ‚ط· ط¥ظ„ظ‰ best ط¥ط°ط§ ظ„ظ… ظٹطھظˆظپط±
          await ytDlp.execPromise([
            url,
            '-f', 'bestvideo[filesize<30M]+bestaudio[filesize<30M]/best[filesize<30M]',
            '-o', outputFile
          ]);
        }

        // طھط£ظƒط¯ ط£ظ† ط§ظ„ظ…ظ„ظپ طھظ… ط¥ظ†ط´ط§ط¤ظ‡
        if (!fs.existsSync(outputFile)) {
          // ط¨ط¹ط¶ ظ†ط³ط® yt-dlp ظ‚ط¯ طھط¶ط¹ ط§ظ…طھط¯ط§ط¯ظ‹ط§ ظ…ط®طھظ„ظپظ‹ط§ط› ط­ط§ظˆظ„ ط§ظ„ط¹ط«ظˆط± ط¹ظ„ظ‰ ظ…ظ„ظپ ظ…ط´ط§ط¨ظ‡
          const candidates = fs.readdirSync(__dirname).filter(f => f.startsWith(`download_${timestamp}`));
          if (candidates.length) {
            // ط§ط³طھط®ط¯ظ… ط£ظˆظ„ ظ…ط±ط´ط­
            const candidate = path.resolve(__dirname, candidates[0]);
            await sendFileToChat(sock, from, candidate, isAudioOnly);
            fs.unlinkSync(candidate);
            return;
          }
          throw new Error('ظ„ظ… ظٹطھظ… ط¥ظ†ط´ط§ط، ظ…ظ„ظپ ط¨ط¹ط¯ ط§ظ„طھط­ظ…ظٹظ„');
        }

        // طھط­ظ‚ظ‚ ظ…ظ† ط§ظ„ط­ط¬ظ… ظˆظ‚ظ… ط¨ط¥ط¹ظ„ط§ظ… ط§ظ„ظ…ط³طھط®ط¯ظ… ط¥ط°ط§ ظƒط¨ظٹط± ط¬ط¯ظ‹ط§
        const stats = fs.statSync(outputFile);
        const limitBytes = 30 * 1024 * 1024; // 30 MB - ط¹ط¯ظ‘ظ„ ط­ط³ط¨ ط­ط¯ظ‘ ظˆط§طھط³ط§ط¨ ط§ظ„ظپط¹ظ„ظٹ
        if (stats.size > limitBytes) {
          await sock.sendMessage(from, { text: 'â‌Œ ط§ظ„ظ…ظ„ظپ ط£ظƒط¨ط± ظ…ظ† ط§ظ„ط­ط¯ ط§ظ„ظ…ط³ظ…ظˆط­ (ط£ظƒط«ط± ظ…ظ† 30MB). ط­ط§ظˆظ„ ط±ط§ط¨ط· ط¨ط¬ظˆط¯ط© ط£ظ‚ظ„ ط£ظˆ ط§ط·ظ„ط¨ ط§ظ„طµظˆطھ ظپظ‚ط·.' });
          fs.unlinkSync(outputFile);
          return;
        }

        // ط£ط±ط³ظ„ ط§ظ„ظ…ظ„ظپ ط¨ط§ط³طھط®ط¯ط§ظ… ط§ظ„ظ…ط³ط§ط± ظ„طھط¬ظ†ظ‘ط¨ طھط­ظ…ظٹظ„ظ‡ ظƒظ€ Buffer ظƒط§ظ…ظ„ ظپظٹ ط§ظ„ط°ط§ظƒط±ط©
        await sendFileToChat(sock, from, outputFile, isAudioOnly);

        // ظ†ط¸ظپ ط§ظ„ظ…ظ„ظپ ط§ظ„ظ…ط¤ظ‚طھ
        if (fs.existsSync(outputFile)) fs.unlinkSync(outputFile);
      } catch (err) {
        console.error('ط®ط·ط£ ط£ط«ظ†ط§ط، ط§ظ„طھط­ظ…ظٹظ„ ط£ظˆ ط§ظ„ط¥ط±ط³ط§ظ„:', err);
        await sock.sendMessage(from, { text: 'â‌Œ ط­ط¯ط« ط®ط·ط£ ط£ط«ظ†ط§ط، ط§ظ„طھط­ظ…ظٹظ„ ط£ظˆ ط§ظ„ظ…ط¹ط§ظ„ط¬ط©. ط§ظ„ط±ط¬ط§ط، ط§ظ„ظ…ط­ط§ظˆظ„ط© ظ…ط¬ط¯ط¯ط§ظ‹ ط¨ط±ط§ط¨ط· ط¢ط®ط± ط£ظˆ ط¨ط¬ظˆط¯ط© ط£ظ‚ظ„.' });
        // ظ†ط¸ظپ ط£ظٹ ظ…ظ„ظپ ط¨ط§ظ‚ظچ
        if (fs.existsSync(outputFile)) fs.unlinkSync(outputFile);
      }
    }
  });
}

async function sendFileToChat(sock, jid, filepath, isAudio) {
  const stats = fs.statSync(filepath);
  if (isAudio) {
    await sock.sendMessage(jid, {
      audio: { url: filepath },
      mimetype: 'audio/mpeg',
      fileLength: stats.size,
      ptt: false
    });
  } else {
    await sock.sendMessage(jid, {
      video: { url: filepath },
      caption: 'طھظ… ط§ظ„طھط­ظ…ظٹظ„ ط¨ظ†ط¬ط§ط­ âœ¨\n(ظ„طھط­ظ…ظٹظ„ ط§ظ„طµظˆطھ ظپظ‚ط· ط£ط±ط³ظ„ ظƒظ„ظ…ط© "طµظˆطھ" ظ…ط¹ ط§ظ„ط±ط§ط¨ط·)',
      fileLength: stats.size
    });
  }
}

startBot().catch(e => {
  console.error('ظپط´ظ„ ط¨ط¯ط، ط§ظ„ط¨ظˆطھ:', e);
});
