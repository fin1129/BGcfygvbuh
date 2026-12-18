// finder-bridge.js
// Handles opening stored files from IndexedDB and copying Finder paths on GitHub Pages.

(function () {
  const PREVIEWABLE_EXTS = new Set([
    'PDF', 'PNG', 'JPG', 'JPEG', 'GIF', 'WEBP', 'SVG', 'TXT', 'MP4', 'MP3', 'HTML'
  ]);

  function openStoredBlob(file) {
    if (!file || !file.blob) return false;
    const blobUrl = URL.createObjectURL(file.blob);
    const a = document.createElement('a');
    a.href = blobUrl;
    a.target = '_blank';
    a.rel = 'noopener';

    if (!PREVIEWABLE_EXTS.has((file.ext || '').toUpperCase())) {
      a.download = file.name;
    }

    document.body.appendChild(a);
    a.click();
    a.remove();

    setTimeout(() => URL.revokeObjectURL(blobUrl), 60000);
    return true;
  }

  function copyPathToClipboard(pathText) {
    if (!pathText) return;
    navigator.clipboard.writeText(pathText).catch(() => {});
  }

  // Override the original openInFinder function in index.html
  window.openInFinder = function (id) {
    const file = (window.shelfFiles || []).find(f => f.id === id);
    if (!file) return;

    const targetPath = (file.folderPath || '').trim();

    // 1. If a real Mac path was pasted, copy it for Cmd+Shift+G in Finder
    if (targetPath) {
      copyPathToClipboard(targetPath);
    }

    // 2. Open the saved copy directly from IndexedDB (works on GitHub Pages)
    if (file.blob) {
      openStoredBlob(file);
    } else if (targetPath && typeof openFileInspector === 'function') {
      openFileInspector(id);
    }
  };
})();
