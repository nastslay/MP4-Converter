<template>
<div class="container">
  <button
    class="theme-toggle-btn"
    @click="toggleDarkMode"
    :title="isDarkMode ? 'Przełącz na jasny tryb' : 'Przełącz na ciemny tryb'"
    :aria-label="isDarkMode ? 'Przełącz na jasny tryb' : 'Przełącz na ciemny tryb'"
  >
    <span class="theme-icon">{{ isDarkMode ? '☀️' : '🌙' }}</span>
    <span class="theme-label">{{ isDarkMode ? 'Tryb Jasny' : 'Tryb Ciemny' }}</span>
  </button>
  <h1>🎬 MP4 / WebP → WebP / GIF</h1>
  <p class="subtitle">Wklej link do X.com, TikTok, MP4 lub wgraj plik MP4 / animowany WebP</p>

  <div class="input-group">
    <label>Wideo (Link lub plik MP4 / WebP):</label>
    <div class="input-row">
      <input type="text" v-model="videoUrl" placeholder="Wklej link do wideo..." :disabled="isConverting || isBatchRunning" />
      <button class="clear-btn" @click="videoUrl = ''" :disabled="isConverting || !videoUrl || isBatchRunning">Wyczyść</button>
    </div>
    <div class="fetch-row">
      <button class="fetch-btn" @click="fetchAndSetDuration" :disabled="isConverting || !videoUrl || isFetching || isBatchRunning">
        {{ isFetching ? 'Pobieranie…' : '⬇ Pobierz z linku' }}
      </button>
      <input type="file" ref="fileInput" accept="video/mp4,video/x-m4v,video/*,image/webp,image/gif" style="display:none" @change="handleFileUpload" />
      <input type="file" ref="imageFileInput" accept="image/*" style="display:none" @change="handleImageFileUpload" />
      <button class="upload-btn" @click="$refs.fileInput.click()" :disabled="isConverting || isFetching || isBatchRunning">📁 Wgraj z dysku</button>
    </div>
  </div>

  <!-- ===== ZDJĘCIA Z LINKU (pobierane w oryginale, bez konwersji) ===== -->
  <div v-if="currentMedia" class="link-media">
    <template v-if="currentMedia.photos.length">
      <h4>🖼️ Zdjęcia w linku: {{ currentMedia.photos.length }}</h4>
      <div v-if="currentMedia.photos.length > 1" class="link-media-select">
        <button class="upload-btn" @click="selectPhotos(true)">☑ Zaznacz wszystkie</button>
        <button class="clear-btn" @click="selectPhotos(false)">☐ Odznacz wszystkie</button>
      </div>
      <div class="link-media-thumbs">
        <label v-for="p in currentMedia.photos" :key="p.name" class="photo-thumb" :class="{ off: !p.selected }">
          <input type="checkbox" v-model="p.selected" />
          <img :src="p.preview" :alt="p.name" />
        </label>
      </div>
      <button class="download-btn" @click="saveFiles(selectedPhotos)" :disabled="!selectedPhotos.length">⬇ Pobierz zaznaczone zdjęcia ({{ selectedPhotos.length }} z {{ currentMedia.photos.length }})</button>
    </template>
    <p v-if="currentMedia.videos.length && currentMedia.photos.length" class="batch-hint">
      W linku jest też wideo — przekonwertuj je poniżej. Przycisk pobierania wyniku zapisze razem z nim zdjęcia.
    </p>
    <template v-if="currentMedia.videos.length > 1">
      <p class="batch-hint">Filmów w linku: {{ currentMedia.videos.length }}. Poniżej przetwarzany jest pierwszy.</p>
      <button class="upload-btn" @click="queueExtraVideos" :disabled="isBatchRunning">➕ Dodaj pozostałe filmy do kolejki</button>
    </template>
  </div>

  <!-- ===== HISTORIA LINKÓW (ostatnie 20, zapisywana w przeglądarce) ===== -->
  <div class="history-section">
    <button class="crop-toggle-btn" :class="{ active: historyOpen }" @click="historyOpen = !historyOpen">
      🕘 {{ historyOpen ? 'Ukryj historię linków' : `Historia linków (${linkHistory.length})` }}
    </button>
    <div v-if="historyOpen" class="history-panel">
      <p v-if="!linkHistory.length" class="batch-hint">Brak zapisanych linków. Linki pobierane i dodawane do kolejki zapisują się tu automatycznie (ostatnie {{ LINK_HISTORY_MAX }}).</p>
      <template v-else>
        <div class="history-actions">
          <button class="upload-btn" @click="copyAllHistory">{{ historyCopiedKey === 'all' ? '✅ Skopiowano' : '📋 Kopiuj wszystkie' }}</button>
          <button class="clear-btn" @click="clearLinkHistory">🗑️ Wyczyść historię</button>
        </div>
        <div class="history-list">
          <div v-for="entry in linkHistory" :key="entry.url" class="history-item">
            <span class="history-url" :title="entry.url">{{ entry.url }}</span>
            <span class="history-btns">
              <button class="history-mini" @click="useHistoryLink(entry.url)" :disabled="isConverting || isBatchRunning" title="Wstaw do pola wideo">⬆</button>
              <button class="history-mini" @click="queueHistoryLink(entry.url)" title="Dodaj do kolejki wsadowej">➕</button>
              <button class="history-mini" @click="copyHistoryLink(entry.url)" title="Kopiuj link">{{ historyCopiedKey === entry.url ? '✅' : '📋' }}</button>
            </span>
          </div>
        </div>
      </template>
    </div>
  </div>

  <!-- ===== PRZETWARZANIE WSADOWE (WIELE PLIKÓW / LINKÓW) ===== -->
  <div class="batch-section">
    <button
      class="crop-toggle-btn"
      :class="{ active: batchPanelOpen }"
      @click="batchPanelOpen = !batchPanelOpen"
      :disabled="isConverting"
    >
      🗂️ {{ batchPanelOpen ? 'Ukryj przetwarzanie wsadowe' : 'Przetwarzanie wsadowe (wiele plików / linków)' }}
    </button>

    <div v-if="batchPanelOpen" class="batch-panel">
      <p class="batch-hint">
        Wczytaj linki z pliku JSON (np. eksport zakładek) albo wybierz wiele plików naraz z dysku.
        Każda pozycja z kolejki zostanie przekonwertowana po kolei, używając aktualnych ustawień
        (format, jakość, kadrowanie, nakładki) ustawionych powyżej — a na koniec pobierzesz
        wszystkie gotowe pliki jednym kliknięciem.
      </p>

      <div class="batch-add-row">
        <input
          type="text"
          class="batch-link-input"
          v-model="batchLinkInput"
          placeholder="Wklej link (lub kilka linków) i kliknij Dodaj…"
          @keyup.enter="addBatchLink"
        />
        <button class="fetch-btn batch-add-btn" @click="addBatchLink" :disabled="!batchLinkInput.trim()">➕ Dodaj</button>
      </div>
      <p v-if="batchAddMessage" class="batch-status-message">{{ batchAddMessage }}</p>

      <div class="batch-upload-row">
        <input type="file" ref="jsonFileInput" accept="application/json,.json" style="display:none" @change="handleBookmarksJsonUpload" />
        <button class="upload-btn" @click="$refs.jsonFileInput.click()" :disabled="isBatchRunning || isConverting">
          📄 Wczytaj linki z pliku JSON
        </button>

        <input type="file" ref="batchFileInput" multiple accept="video/mp4,video/x-m4v,video/*,image/webp,image/gif" style="display:none" @change="handleBatchFilesUpload" />
        <button class="upload-btn" @click="$refs.batchFileInput.click()" :disabled="isBatchRunning || isConverting">
          📁 Wybierz wiele plików z dysku
        </button>

        <button class="clear-btn" @click="clearBatchQueue" :disabled="isBatchRunning || !batchItems.length">
          🧹 Wyczyść kolejkę
        </button>
      </div>

      <div class="batch-options-row">
        <label class="checkbox-label">
          <input type="checkbox" v-model="batchUseFullDuration" :disabled="isBatchRunning" />
          Użyj pełnej długości każdego pliku (ignoruj ręcznie ustawiony zakres Start/Koniec)
        </label>
        <label class="checkbox-label">
          <input type="checkbox" v-model="batchIncludePhotos" :disabled="isBatchRunning" />
          Dołącz też zdjęcia (photo) z JSON — pobierane w oryginale, bez konwersji
        </label>
        <label class="checkbox-label">
          <input type="checkbox" v-model="batchDownloadAsZip" :disabled="isDownloadingBatch" />
          Pobierz wszystkie jako jeden plik ZIP (zalecane — pojedyncze pliki mogą zostać zablokowane przez przeglądarkę)
        </label>
      </div>

      <p v-if="batchStatusMessage" class="batch-status-message">⏳ {{ batchStatusMessage }}</p>

      <div v-if="batchItems.length" class="batch-queue">
        <div class="batch-queue-header">
          Kolejka: {{ batchDoneCount }} / {{ batchItems.length }} gotowych{{ batchErrorCount ? ` · ${batchErrorCount} z błędem` : '' }}
        </div>
        <div class="batch-list">
          <div v-for="item in batchItems" :key="item.id" class="batch-item" :class="'batch-status-' + item.status">
            <span class="batch-item-status">
              {{ item.status === 'done' ? '✅' : item.status === 'processing' ? '⏳' : item.status === 'error' ? '⚠️' : '⬜' }}
            </span>
            <span class="batch-item-label" :title="item.source">{{ item.label }}</span>
            <span v-if="item.durationMs && (item.status === 'done' || item.status === 'error')" class="batch-item-duration">
              {{ (item.durationMs / 1000).toFixed(1) }}s
            </span>
            <span v-if="item.status === 'error'" class="batch-item-error" :title="item.errorMsg">{{ item.errorMsg }}</span>
            <button v-if="item.status === 'done'" class="batch-item-dl" @click="downloadBatchItem(item)" title="Pobierz ten plik">⬇</button>
            <button class="batch-item-remove" @click="removeBatchItem(item.id)" :disabled="item.status === 'processing'" title="Usuń z kolejki">✕</button>
            <div v-if="item.files?.length" class="link-media-thumbs batch-thumbs">
              <label v-for="p in item.files" :key="p.name" class="photo-thumb" :class="{ off: !p.selected }" title="Zaznaczone zdjęcia zostaną pobrane">
                <input type="checkbox" v-model="p.selected" />
                <img :src="p.preview" :alt="p.name" />
              </label>
            </div>
          </div>
        </div>
      </div>

      <div class="batch-actions">
        <button
          class="fetch-btn"
          @click="runBatch"
          :disabled="isBatchRunning || isConverting || isFetching || !batchItems.length || batchDoneCount === batchItems.length"
        >
          {{ isBatchRunning ? '⏳ Przetwarzanie…' : '▶ Uruchom przetwarzanie wsadowe' }}
        </button>
        <button
          v-if="batchHasErrors && !isBatchRunning"
          class="upload-btn"
          @click="retryFailedBatchItems"
          :title="`Ponów tylko ${batchErrorCount} nieudanych pozycji`"
        >
          🔁 Spróbuj ponownie ({{ batchErrorCount }} błędnych)
        </button>
        <button v-if="isBatchRunning" class="clear-btn" @click="stopBatch">⏹ Zatrzymaj po bieżącym pliku</button>
        <button class="download-btn" @click="downloadAllBatchResults" :disabled="!batchDoneCount || isDownloadingBatch">
          {{ isDownloadingBatch ? '⏳ Pobieranie…' : (batchDownloadAsZip ? `⬇ Pobierz jako ZIP (${batchDoneCount})` : `⬇ Pobierz wszystkie gotowe (${batchDoneCount})`) }}
        </button>
      </div>
    </div>
  </div>

  <div class="params-grid">
    <div class="param-field">
      <label>Czas startu (s):</label>
      <input type="number" v-model.number="startTime" min="0" step="0.5" :disabled="isConverting" />
      <div class="btn-row">
        <button class="num-btn" @click="adjust('startTime', -0.5)" :disabled="isConverting">−</button>
        <button class="num-btn" @click="adjust('startTime', 0.5)" :disabled="isConverting">+</button>
      </div>
    </div>
    <div class="param-field">
      <label>Czas końca (s):</label>
      <input type="number" v-model.number="endTime" min="0.5" step="0.5" :disabled="isConverting" />
      <div class="btn-row">
        <button class="num-btn" @click="adjust('endTime', -0.5)" :disabled="isConverting">−</button>
        <button class="num-btn" @click="adjust('endTime', 0.5)" :disabled="isConverting">+</button>
      </div>
    </div>
    <div class="param-field">
      <div class="label-row">
        <label>FPS (klatki/s):</label>
        <input
          type="number"
          class="min-limit-input"
          v-model.number="minFps"
          min="1"
          max="30"
          step="1"
          placeholder="min"
          title="Minimalne FPS, poniżej którego skrypt nie zejdzie przy dopasowywaniu do limitu rozmiaru (puste = bez ograniczenia)"
          :disabled="isConverting || isBatchRunning"
        />
      </div>
      <input type="number" v-model.number="fps" min="1" max="30" step="1" :disabled="isConverting" />
      <div class="btn-row">
        <button class="num-btn" @click="adjust('fps', -1)" :disabled="isConverting">−</button>
        <button class="num-btn" @click="adjust('fps', 1)" :disabled="isConverting">+</button>
      </div>
    </div>
    <div class="param-field">
      <div class="label-row">
        <label>Szerokość (px):</label>
        <input
          type="number"
          class="min-limit-input"
          v-model.number="minWidth"
          min="100"
          max="1280"
          step="10"
          placeholder="min"
          title="Minimalna szerokość, poniżej której skrypt nie zejdzie przy dopasowywaniu do limitu rozmiaru (puste = bez ograniczenia)"
          :disabled="isConverting || isBatchRunning"
        />
        <label class="checkbox-label">
          <input type="checkbox" v-model="useOriginalWidth" :disabled="isConverting" />
          Oryginalny rozmiar
        </label>
      </div>
      <input type="number" v-model.number="width" min="100" max="1280" step="10" :disabled="isConverting || useOriginalWidth" />
      <div class="btn-row">
        <button class="num-btn" @click="adjust('width', -10)" :disabled="isConverting || useOriginalWidth">−</button>
        <button class="num-btn" @click="adjust('width', 10)" :disabled="isConverting || useOriginalWidth">+</button>
      </div>
    </div>
    <div class="param-field quality-field">
      <div class="quality-header">
        <label>Jakość (0-100):</label>
        <span class="quality-value">{{ quality }}</span>
      </div>
      <div class="quality-controls">
        <button class="num-btn" @click="quality = Math.max(0, quality - 5)" :disabled="isConverting || quality <= 0">−5</button>
        <button class="num-btn" @click="quality = Math.max(0, quality - 1)" :disabled="isConverting || quality <= 0">−1</button>
        <input type="range" v-model.number="quality" min="0" max="100" :disabled="isConverting" />
        <button class="num-btn" @click="quality = Math.min(100, quality + 1)" :disabled="isConverting || quality >= 100">+1</button>
        <button class="num-btn" @click="quality = Math.min(100, quality + 5)" :disabled="isConverting || quality >= 100">+5</button>
      </div>
    </div>
    <div class="param-field size-estimate">
      <label>📏 Prognozowany rozmiar {{ outputFormat.toUpperCase() }}:</label>
      <div class="estimate-display">
        <span class="estimate-value">{{ estimatedSize !== null ? formatFileSize(estimatedSize) : '—' }}</span>
        <span class="estimate-note">(po analizie)</span>
      </div>
      <p v-if="sizeConfidence" class="estimate-confidence">Dokładność: ok. {{ Math.round(sizeConfidence * 100) }}%</p>
    </div>
    <div class="param-field size-limit">
      <label>
        <input type="checkbox" v-model="limitSizeEnabled" :disabled="isConverting" />
        Ogranicz rozmiar maksymalny
      </label>
      <div v-if="limitSizeEnabled" class="limit-control">
        <input type="number" v-model.number="targetSizeMB" min="0.1" max="50" step="0.5" :disabled="isConverting" />
        <span>MB</span>
      </div>
      <button class="analyze-btn" @click="analyzeAndEstimate()" :disabled="isConverting || !videoUrl || inputExt === 'webp' || isBatchRunning">
        🔍 Analizuj rozmiar
      </button>
    </div>
  </div>

  <!-- Format wyjściowy -->
  <div class="format-selector">
    <label class="format-label">Format wyjściowy:</label>
    <div class="format-options">
      <button class="format-btn" :class="{ active: outputFormat === 'webp' }" @click="outputFormat = 'webp'" :disabled="isConverting">
        <span class="format-icon">🖼️</span><span>WebP</span>
      </button>
      <button class="format-btn" :class="{ active: outputFormat === 'gif' }" @click="outputFormat = 'gif'" :disabled="isConverting">
        <span class="format-icon">🎞️</span><span>GIF</span>
      </button>
      <button class="format-btn" :class="{ active: outputFormat === 'mp4' }" @click="outputFormat = 'mp4'" :disabled="isConverting">
        <span class="format-icon">🎬</span><span>MP4</span>
      </button>
    </div>
  </div>

  <!-- Metadane źródła -->
  <div v-if="originalWidth" class="original-meta">
    <h4>📁 Informacje o źródle</h4>
    <div class="meta-grid">
      <div><span>Format:</span> {{ inputExt.toUpperCase() }}</div>
      <div><span>Rozmiar:</span> {{ formatFileSize(originalSize) }}</div>
      <div><span>Wymiary:</span> {{ originalWidth }}×{{ originalHeight }} px</div>
      <div><span>FPS:</span> {{ originalFps }}</div>
      <div><span>Czas trwania:</span> {{ originalDuration?.toFixed(2) }} s</div>
    </div>
  </div>

  <!-- ===== SEKCJA CROP + EDYTOR TEKSTU ===== -->
  <div class="crop-section">
    <button
      class="crop-toggle-btn"
      :class="{ active: editPanelOpen }"
      @click="toggleEditPanel"
      :disabled="isConverting"
    >
      ✂️✏️ {{ editPanelOpen ? 'Wyłącz przycinanie i edycję' : 'Przytnij i edytuj' }}
    </button>

    <div v-if="editPanelOpen" class="edit-panel">
      <!-- CROP CONTROLS -->
      <div class="crop-controls">
        <div
          class="section-label clickable-section-label"
          @click="cropPanelOpen = !cropPanelOpen"
          role="button"
          tabindex="0"
          :aria-expanded="cropPanelOpen"
        >
          ✂️ Kadrowanie
          <span class="toggle-arrow">{{ cropPanelOpen ? '▼ (zwiń)' : '▶ (rozwiń)' }}</span>
        </div>
        <template v-if="cropPanelOpen">
          <div class="sync-row">
            <label><input type="checkbox" v-model="syncVertical" :disabled="isConverting" /> Synchronizuj (Góra/Dół)</label>
          </div>
          <div class="crop-grid">
            <div class="crop-field">
              <label>⬆ Góra (px):</label>
              <input type="number" v-model.number="cropTop" min="0" step="5" :disabled="isConverting" />
              <div class="btn-row">
                <button class="num-btn" @click="adjustCrop('cropTop', -5)" :disabled="isConverting">−</button>
                <button class="num-btn" @click="adjustCrop('cropTop', 5)" :disabled="isConverting">+</button>
              </div>
            </div>
            <div class="crop-field">
              <label>⬇ Dół (px):</label>
              <input type="number" v-model.number="cropBottom" min="0" step="5" :disabled="isConverting" />
              <div class="btn-row">
                <button class="num-btn" @click="adjustCrop('cropBottom', -5)" :disabled="isConverting">−</button>
                <button class="num-btn" @click="adjustCrop('cropBottom', 5)" :disabled="isConverting">+</button>
              </div>
            </div>
          </div>
          <div class="sync-row">
            <label><input type="checkbox" v-model="syncHorizontal" :disabled="isConverting" /> Synchronizuj (Lewo/Prawo)</label>
          </div>
          <div class="crop-grid">
            <div class="crop-field">
              <label>⬅ Lewo (px):</label>
              <input type="number" v-model.number="cropLeft" min="0" step="5" :disabled="isConverting" />
              <div class="btn-row">
                <button class="num-btn" @click="adjustCrop('cropLeft', -5)" :disabled="isConverting">−</button>
                <button class="num-btn" @click="adjustCrop('cropLeft', 5)" :disabled="isConverting">+</button>
              </div>
            </div>
            <div class="crop-field">
              <label>➡ Prawo (px):</label>
              <input type="number" v-model.number="cropRight" min="0" step="5" :disabled="isConverting" />
              <div class="btn-row">
                <button class="num-btn" @click="adjustCrop('cropRight', -5)" :disabled="isConverting">−</button>
                <button class="num-btn" @click="adjustCrop('cropRight', 5)" :disabled="isConverting">+</button>
              </div>
            </div>
          </div>
          <div class="crop-row-btns">
            <button class="reset-crop-btn" @click="resetCrop" :disabled="isConverting">🔄 Resetuj kadrowanie</button>
            <div v-if="cropTop || cropBottom || cropLeft || cropRight" class="crop-summary">
              Wynikowy kadr:
              <strong v-if="previewNaturalWidth">{{ previewNaturalWidth - cropLeft - cropRight }} × {{ previewNaturalHeight - cropTop - cropBottom }} px</strong>
              <span v-else>(oryg. − {{ cropLeft + cropRight }}px szer., − {{ cropTop + cropBottom }}px wys.)</span>
            </div>
          </div>
          <p class="crop-drag-hint">💡 Możesz przeciągać ramkę kadru bezpośrednio na podglądzie.</p>
        </template>
      </div>

      <!-- FLIP / TRANSFORM CONTROLS -->
      <div class="transform-controls">
        <div
          class="section-label clickable-section-label"
          @click="transformPanelOpen = !transformPanelOpen"
          role="button"
          tabindex="0"
          :aria-expanded="transformPanelOpen"
        >
          🪞 Przekształcenia
          <span class="toggle-arrow">{{ transformPanelOpen ? '▼ (zwiń)' : '▶ (rozwiń)' }}</span>
        </div>
        <template v-if="transformPanelOpen">
          <div class="transform-grid">
            <button class="transform-btn" :class="{ active: flipHorizontal }" @click="() => { flipHorizontal = !flipHorizontal; redrawPreviewOverlay() }" :disabled="isConverting">
              ↔️ Odbij poziomo
            </button>
            <button class="transform-btn" :class="{ active: flipVertical }" @click="() => { flipVertical = !flipVertical; redrawPreviewOverlay() }" :disabled="isConverting">
              ↕️ Odbij pionowo
            </button>
            <button class="transform-btn" :class="{ active: rotate90 !== 0 }" @click="() => { rotate90 = (rotate90 + 90) % 360; redrawPreviewOverlay() }" :disabled="isConverting">
              🔄 Obróć 90° ({{ rotate90 }}°)
            </button>
            <button class="transform-btn" @click="() => { flipHorizontal = false; flipVertical = false; rotate90 = 0; redrawPreviewOverlay() }" :disabled="isConverting">
              ♻️ Resetuj przekształcenia
            </button>
          </div>
        </template>
      </div>

      <!-- TEXT EDITOR CONTROLS -->
      <div class="text-controls">
        <div
          class="section-label clickable-section-label"
          @click="textPanelOpen = !textPanelOpen"
          role="button"
          tabindex="0"
          :aria-expanded="textPanelOpen"
        >
          ✏️ Tekst na obrazie
          <span class="toggle-arrow">{{ textPanelOpen ? '▼ (zwiń)' : '▶ (rozwiń)' }}</span>
        </div>
        <template v-if="textPanelOpen">
          <div class="textbox-tabs-row">
            <div class="textbox-tabs">
              <button
                v-for="(item, idx) in overlays"
                :key="idx"
                class="tb-tab"
                :class="{ active: activeOverlayIdx === idx }"
                @click="activeOverlayIdx = idx"
              >
                <span class="tb-tab-num">{{ idx + 1 }}</span>
                <span v-if="item.type === 'text'" class="tb-tab-preview">{{ item.text ? item.text.slice(0, 8) + (item.text.length > 8 ? '…' : '') : '(pusty)' }}</span>
                <span v-else class="tb-tab-preview">🖼️ obrazek</span>
              </button>
            </div>
            <div class="textbox-tab-actions">
              <button class="tab-action-btn tab-add" @click="addTextOverlay" :disabled="overlays.length >= 10" title="Dodaj tekst">
                <span class="tab-action-icon">＋</span>
                <span class="tab-action-label">Dodaj tekst</span>
              </button>
              <button class="tab-action-btn tab-add-img" @click="openAddImagePicker" :disabled="overlays.length >= 10" title="Wgraj obraz z dysku">
                <span class="tab-action-icon">🖼️</span>
                <span class="tab-action-label">Wgraj obraz z dysku</span>
              </button>
              <button class="tab-action-btn tab-remove" @click="removeOverlay" :disabled="overlays.length <= 1" title="Usuń aktywną nakładkę">🗑</button>
            </div>
          </div>
          <div v-if="activeOverlay" class="textbox-controls">
            <template v-if="activeOverlay.type === 'text'">
              <div class="tc-field-group">
                <label class="tc-label">Tekst</label>
                <div class="text-input-row">
                  <input
                    type="text"
                    v-model="activeOverlay.text"
                    placeholder="Wpisz tekst lub emoji…"
                    class="text-input"
                    ref="textInputRef"
                    @input="redrawPreviewOverlay"
                  />
                  <button class="emoji-toggle-btn" @click="toggleEmojiPicker" title="Wstaw emoji">😀</button>
                </div>
                <div v-if="showEmojiPicker" class="emoji-picker">
                  <div class="emoji-cats">
                    <button
                      v-for="cat in emojiCategories"
                      :key="cat.name"
                      class="emoji-cat-btn"
                      :class="{ active: activeCat === cat.name }"
                      @click="activeCat = cat.name"
                    >{{ cat.icon }}</button>
                  </div>
                  <div class="emoji-grid">
                    <button
                      v-for="em in currentEmojis"
                      :key="em"
                      class="emoji-btn"
                      @click="insertEmoji(em)"
                    >{{ em }}</button>
                  </div>
                </div>
              </div>
              <div class="tc-field-row style-font-row">
                <div class="tc-field-group tc-field-grow">
                  <label class="tc-label">Czcionka</label>
                  <select class="tc-select" v-model="activeOverlay.fontFamily" @change="redrawPreviewOverlay">
                    <option value="Impact">Impact</option>
                    <option value="Arial">Arial</option>
                    <option value="Arial Black">Arial Black</option>
                    <option value="Georgia">Georgia</option>
                    <option value="Times New Roman">Times New Roman</option>
                    <option value="Courier New">Courier New</option>
                    <option value="Verdana">Verdana</option>
                    <option value="Trebuchet MS">Trebuchet MS</option>
                    <option value="Comic Sans MS">Comic Sans MS</option>
                  </select>
                </div>
                <div class="tc-field-group fontsize-field">
                  <label class="tc-label">Rozmiar (px)</label>
                  <div class="btn-row">
                    <button class="num-btn wide-btn" @click="() => { activeOverlay.fontSize = Math.max(8, activeOverlay.fontSize - 2); redrawPreviewOverlay() }">−</button>
                    <input type="number" v-model.number="activeOverlay.fontSize" min="8" max="500" class="tc-num-input" @change="redrawPreviewOverlay" />
                    <button class="num-btn wide-btn" @click="() => { activeOverlay.fontSize = Math.min(500, activeOverlay.fontSize + 2); redrawPreviewOverlay() }">+</button>
                  </div>
                </div>
                <div class="tc-field-group strokewidth-field">
                  <label class="tc-label">Grub. obrysu</label>
                  <div class="btn-row">
                    <button class="num-btn wide-btn" @click="() => { activeOverlay.strokeWidth = Math.max(0, activeOverlay.strokeWidth - 1); redrawPreviewOverlay() }">−</button>
                    <input type="number" v-model.number="activeOverlay.strokeWidth" min="0" max="20" class="tc-num-input-sm" @change="redrawPreviewOverlay" />
                    <button class="num-btn wide-btn" @click="() => { activeOverlay.strokeWidth = Math.min(20, activeOverlay.strokeWidth + 1); redrawPreviewOverlay() }">+</button>
                  </div>
                </div>
              </div>
              <div class="tc-field-row style-color-row">
                <div class="tc-field-group style-field">
                  <label class="tc-label">Styl</label>
                  <div class="style-toggles">
                    <button class="style-btn" :class="{ active: activeOverlay.bold }" @click="() => { activeOverlay.bold = !activeOverlay.bold; redrawPreviewOverlay() }"><strong>B</strong></button>
                    <button class="style-btn" :class="{ active: activeOverlay.italic }" @click="() => { activeOverlay.italic = !activeOverlay.italic; redrawPreviewOverlay() }"><em>I</em></button>
                    <button class="style-btn" :class="{ active: activeOverlay.underline }" @click="() => { activeOverlay.underline = !activeOverlay.underline; redrawPreviewOverlay() }"><u>U</u></button>
                    <button class="style-btn" :class="{ active: activeOverlay.shadow }" @click="() => { activeOverlay.shadow = !activeOverlay.shadow; redrawPreviewOverlay() }">Cień</button>
                  </div>
                </div>
                <div class="tc-field-group">
                  <label class="tc-label">Kolor tekstu</label>
                  <div class="color-row">
                    <input type="color" v-model="activeOverlay.color" class="color-pick" @input="redrawPreviewOverlay" />
                    <span class="color-hex">{{ activeOverlay.color }}</span>
                  </div>
                </div>
                <div class="tc-field-group">
                  <label class="tc-label">Obrys / cień</label>
                  <div class="color-row">
                    <input type="color" v-model="activeOverlay.shadowColor" class="color-pick" @input="redrawPreviewOverlay" />
                    <span class="color-hex">{{ activeOverlay.shadowColor }}</span>
                  </div>
                </div>
              </div>
              <div class="tc-field-group">
                <div class="tc-label-row">
                  <label class="tc-label">Obrót</label>
                  <span class="tc-value">{{ activeOverlay.rotation }}°</span>
                  <button class="reset-small-btn" @click="() => { activeOverlay.rotation = 0; redrawPreviewOverlay() }">Reset</button>
                </div>
                <div class="slider-edge-row">
                  <button class="slider-edge-btn" @click="() => { activeOverlay.rotation = Math.max(-180, activeOverlay.rotation - 1); redrawPreviewOverlay() }" title="−1°">−</button>
                  <input type="range" v-model.number="activeOverlay.rotation" min="-180" max="180" step="1" class="tc-range" @input="redrawPreviewOverlay" />
                  <button class="slider-edge-btn" @click="() => { activeOverlay.rotation = Math.min(180, activeOverlay.rotation + 1); redrawPreviewOverlay() }" title="+1°">+</button>
                </div>
              </div>
              <div class="tc-field-group">
                <div class="tc-label-row">
                  <label class="tc-label">Przezroczystość</label>
                  <span class="tc-value">{{ Math.round(activeOverlay.opacity * 100) }}%</span>
                </div>
                <div class="slider-edge-row">
                  <button class="slider-edge-btn" @click="() => { activeOverlay.opacity = Math.max(0.1, +(activeOverlay.opacity - 0.05).toFixed(2)); redrawPreviewOverlay() }" title="−5%">−</button>
                  <input type="range" v-model.number="activeOverlay.opacity" min="0.1" max="1" step="0.05" class="tc-range" @input="redrawPreviewOverlay" />
                  <button class="slider-edge-btn" @click="() => { activeOverlay.opacity = Math.min(1, +(activeOverlay.opacity + 0.05).toFixed(2)); redrawPreviewOverlay() }" title="+5%">+</button>
                </div>
              </div>
            </template>
            <template v-else-if="activeOverlay.type === 'image'">
              <div class="tc-field-group">
                <label class="tc-label">Wgraj obraz z dysku</label>
                <div class="image-preview-box">
                  <img :src="activeOverlay.imageSrc" alt="" style="max-height:80px; max-width:100%;" />
                </div>
                <button class="change-img-btn" @click="openReplaceImagePicker">Zmień obraz</button>
              </div>
              <div class="tc-field-group">
                <div class="tc-label-row">
                  <label class="tc-label">Skala</label>
                  <span class="tc-value">{{ activeOverlay.scale.toFixed(2) }}×</span>
                </div>
                <div class="slider-edge-row">
                  <button class="slider-edge-btn" @click="() => { activeOverlay.scale = Math.max(0.1, +(activeOverlay.scale - 0.25).toFixed(2)); redrawPreviewOverlay() }" title="−0.25">−</button>
                  <input type="range" v-model.number="activeOverlay.scale" min="0.1" max="5" step="0.25" class="tc-range" @input="redrawPreviewOverlay" />
                  <button class="slider-edge-btn" @click="() => { activeOverlay.scale = Math.min(5, +(activeOverlay.scale + 0.25).toFixed(2)); redrawPreviewOverlay() }" title="+0.25">+</button>
                </div>
              </div>
              <div class="tc-field-group">
                <div class="tc-label-row">
                  <label class="tc-label">Obrót</label>
                  <span class="tc-value">{{ activeOverlay.rotation }}°</span>
                  <button class="reset-small-btn" @click="() => { activeOverlay.rotation = 0; redrawPreviewOverlay() }">Reset</button>
                </div>
                <div class="slider-edge-row">
                  <button class="slider-edge-btn" @click="() => { activeOverlay.rotation = Math.max(-180, activeOverlay.rotation - 1); redrawPreviewOverlay() }" title="−1°">−</button>
                  <input type="range" v-model.number="activeOverlay.rotation" min="-180" max="180" step="1" class="tc-range" @input="redrawPreviewOverlay" />
                  <button class="slider-edge-btn" @click="() => { activeOverlay.rotation = Math.min(180, activeOverlay.rotation + 1); redrawPreviewOverlay() }" title="+1°">+</button>
                </div>
              </div>
              <div class="tc-field-group">
                <div class="tc-label-row">
                  <label class="tc-label">Przezroczystość</label>
                  <span class="tc-value">{{ Math.round(activeOverlay.opacity * 100) }}%</span>
                </div>
                <div class="slider-edge-row">
                  <button class="slider-edge-btn" @click="() => { activeOverlay.opacity = Math.max(0.1, +(activeOverlay.opacity - 0.05).toFixed(2)); redrawPreviewOverlay() }" title="−5%">−</button>
                  <input type="range" v-model.number="activeOverlay.opacity" min="0.1" max="1" step="0.05" class="tc-range" @input="redrawPreviewOverlay" />
                  <button class="slider-edge-btn" @click="() => { activeOverlay.opacity = Math.min(1, +(activeOverlay.opacity + 0.05).toFixed(2)); redrawPreviewOverlay() }" title="+5%">+</button>
                </div>
              </div>
            </template>
          </div>
        </template>
      </div>

      <!-- UNIFIED PREVIEW CANVAS -->
      <div class="preview-section">
        <p class="preview-label" v-if="previewFrame">
          Podgląd — przeciągnij tekst/obrazek lub ramkę kadru palcem/myszą
          <span v-if="previewNaturalWidth" class="preview-dims">({{ previewNaturalWidth }}×{{ previewNaturalHeight }}px)</span>
        </p>
        <div
          v-if="previewFrame"
          class="unified-preview-wrapper"
          ref="previewWrapper"
        >
          <img
            ref="previewImg"
            :src="previewFrame"
            alt=""
            style="display:none"
            @load="onPreviewLoaded"
          />
          <canvas
            ref="unifiedCanvas"
            class="unified-canvas"
            :class="{ 'crop-dragging': isCropDraggingActive }"
            @mousedown.prevent="onCanvasMouseDown"
            @mousemove.prevent="onCanvasMouseMove"
            @mouseup.prevent="onCanvasMouseUp"
            @mouseleave.prevent="onCanvasMouseUp"
            @touchstart.prevent="onCanvasTouchStart"
            @touchmove.prevent="onCanvasTouchMove"
            @touchend.prevent="onCanvasTouchEnd"
          ></canvas>
        </div>
        <p v-else-if="isLoadingPreview" class="preview-loading">⏳ Ładowanie podglądu…</p>
        <p v-else class="preview-loading">Podgląd pojawi się po załadowaniu wideo.</p>
      </div>
    </div>
  </div>

  <button class="convert-btn" @click="convert" :disabled="isConverting || !videoUrl || isBatchRunning || isPhotoOnlyLink">
    {{ isConverting ? 'Konwertowanie…' : (inputExt === 'webp' ? 'Zastosuj zmiany i wygeneruj ' + outputFormat.toUpperCase() : 'Konwertuj do ' + outputFormat.toUpperCase()) }}
  </button>

  <!-- ===== SCHOWEK - KLIPBOARD ===== -->
  <div class="clipboard-section">
    <button
      class="clipboard-toggle-btn"
      :class="{ active: clipboardOpen }"
      @click="clipboardOpen = !clipboardOpen"
    >
      📋 {{ clipboardOpen ? 'Zwiń schowek' : 'Rozwiń schowek' }}
    </button>

    <div v-if="clipboardOpen" class="clipboard-panel">
      <div class="clipboard-info">
        <p><strong>📌 Instrukcja:</strong> Schowek służy do tworzenia własnego tekstu, który zostanie skopiowany po kliknięciu "Skopiuj informacje". Użyj przycisków poniżej, aby wstawić dynamiczne parametry z konwersji.</p>
        <p><strong>💡 Przykład:</strong> <code>Po konwersji plik ma {conv_size} i {conv_fps} FPS</code> → <code>Po konwersji plik ma 2.45 MB i 20 FPS</code></p>
        <p><strong>💾 Zapisywanie:</strong> Twoja treść jest automatycznie zapisywana w przeglądarce i będzie dostępna przy następnej wizycie.</p>
      </div>

      <div class="clipboard-editor">
        <label class="clipboard-label">Twoja treść:</label>
        <textarea
          ref="clipboardTextarea"
          v-model="clipboardText"
          class="clipboard-textarea"
          placeholder="Wpisz tutaj swój tekst, używając przycisków poniżej do wstawiania parametrów..."
          @focus="saveSelection"
          @click="saveSelection"
          @keyup="saveSelection"
        ></textarea>
        <button class="clipboard-clear-btn" @click="clipboardText = ''" :disabled="!clipboardText">🗑 Wyczyść</button>
      </div>

      <div class="clipboard-insert-section">
        <label class="clipboard-label">Wstaw parametry:</label>
        
        <div class="insert-group">
          <div class="insert-group-label">📁 Źródło - pełne bloki:</div>
          <div class="insert-buttons">
            <button class="insert-btn" @click="insertToken('src_full')" title="Wstaw wszystkie informacje o źródle">Wszystko o źródle</button>
          </div>
        </div>

        <div class="insert-group">
          <div class="insert-group-label">📁 Źródło - pojedyncze:</div>
          <div class="insert-buttons">
            <button class="insert-btn" @click="insertToken('src_format')">Format</button>
            <button class="insert-btn" @click="insertToken('src_size')">Rozmiar</button>
            <button class="insert-btn" @click="insertToken('src_dimensions')">Wymiary</button>
            <button class="insert-btn" @click="insertToken('src_fps')">FPS</button>
            <button class="insert-btn" @click="insertToken('src_duration')">Czas trwania</button>
            <button class="insert-btn" @click="insertToken('src_link')">Link do źródła</button>
          </div>
        </div>

        <div class="insert-group">
          <div class="insert-group-label">🎞️ Konwersja - pełne bloki:</div>
          <div class="insert-buttons">
            <button class="insert-btn" @click="insertToken('conv_full')" title="Wstaw wszystkie informacje o konwersji">Wszystko o konwersji</button>
            <button class="insert-btn" @click="insertToken('conv_comparison')" title="Wstaw porównanie procentowe parametrów">% porównanie parametrów</button>
          </div>
        </div>

        <div class="insert-group">
          <div class="insert-group-label">🎞️ Konwersja - pojedyncze:</div>
          <div class="insert-buttons">
            <button class="insert-btn" @click="insertToken('conv_format')">Format</button>
            <button class="insert-btn" @click="insertToken('conv_size')">Rozmiar</button>
            <button class="insert-btn" @click="insertToken('conv_dimensions')">Wymiary</button>
            <button class="insert-btn" @click="insertToken('conv_fps')">FPS</button>
            <button class="insert-btn" @click="insertToken('conv_duration')">Czas trwania</button>
            <button class="insert-btn" @click="insertToken('conv_compression')">% Kompresji</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div v-if="isConverting" class="loader-container">
    <div class="spinner"></div>
    <p class="loader-text">{{ conversionStage || 'Trwa przetwarzanie...' }}</p>
  </div>
  <div v-if="error" class="error">{{ error }}</div>

  <!-- ===== WYNIK KONWERSJI ===== -->
  <div v-if="resultUrl" class="result-area">
    <h3>Wynik:</h3>
    <video v-if="outputFormat === 'mp4'" :src="resultUrl" controls playsinline></video>
    <img v-else :src="resultUrl" :alt="'Wynikowy ' + outputFormat.toUpperCase()" />
    <div class="result-meta-row">
      <div class="result-meta-box">
        <h4>📁 Źródło</h4>
        <div class="meta-grid">
          <div><span>Format:</span> {{ inputExt.toUpperCase() }}</div>
          <div><span>Rozmiar:</span> {{ formatFileSize(originalSize) }}</div>
          <div><span>Wymiary:</span> {{ originalWidth }}×{{ originalHeight }} px</div>
          <div><span>FPS:</span> {{ originalFps }}</div>
          <div><span>Czas trwania:</span> {{ originalDuration?.toFixed(2) }} s</div>
          <div><span>% Kompresji:</span> 0%</div>
        </div>
      </div>
      <div class="result-meta-box">
        <h4>🎞️ Konwersja</h4>
        <div class="meta-grid">
          <div><span>Format:</span> {{ outputFormat.toUpperCase() }}</div>
          <div><span>Rozmiar:</span> {{ formatFileSize(resultBlob?.size || 0) }}</div>
          <div><span>Wymiary:</span> {{ resultWidth }}×{{ resultHeight }} px</div>
          <div><span>FPS:</span> {{ fps }}</div>
          <div><span>Czas trwania:</span> {{ resultDuration?.toFixed(2) }} s</div>
          <div><span>% Kompresji:</span> {{ 100 - quality }}%</div>
        </div>
      </div>
    </div>
    <div class="result-actions">
      <button class="download-btn" @click="downloadResult">⬇ Pobierz {{ outputFormat.toUpperCase() }}{{ selectedPhotos.length ? ` + zdjęcia (${selectedPhotos.length})` : '' }}</button>
      <button class="copy-info-btn" @click="copyClipboard">{{ infoCopied ? '✅ Skopiowano!' : '📋 Skopiuj informacje' }}</button>
    </div>
  </div>

  <p class="note">
    Uwaga: pierwsze uruchomienie FFmpeg.wasm ładuje ~30 MB plików. Kolejne konwersje będą szybsze.<br>
    Edycja plików WebP (crop / zmiana FPS / jakości) wymaga przeglądarki z ImageDecoder (Chrome/Edge).
  </p>
</div>
</template>

<script setup>
import { ref, computed, onMounted, watch, nextTick } from 'vue';
import { FFmpeg } from '@ffmpeg/ffmpeg';
import { fetchFile, toBlobURL } from '@ffmpeg/util';
import JSZip from 'jszip';
import { extractTweetId } from './xVideoFetcher.js';

// ---- Stan aplikacji ----
const videoUrl   = ref('');
const startTime  = ref(0);
const endTime    = ref(20);
// Jedno źródło domyślnych parametrów — używane także po pobraniu nowego pliku.
const DEFAULT_FPS = 15;
const DEFAULT_WIDTH = 310;
const DEFAULT_QUALITY = 50;
const fps        = ref(DEFAULT_FPS);
const width      = ref(DEFAULT_WIDTH);
const quality    = ref(DEFAULT_QUALITY);
const useOriginalWidth = ref(false);
const outputFormat = ref('gif');
const limitSizeEnabled = ref(false);
const _savedSize = parseFloat(localStorage.getItem('targetSizeMB') ?? '');
const targetSizeMB = ref(isNaN(_savedSize) ? 10 : _savedSize);
watch(targetSizeMB, (val) => {
  try { localStorage.setItem('targetSizeMB', String(val)); } catch(e) {}
}, { immediate: true });
// Minimalne wartości FPS / Szerokości, poniżej których automatyczne dopasowanie
// do limitu rozmiaru nie może zejść. Puste pole = brak ograniczenia (funkcja wyłączona).
function loadSavedMin(key) {
  try {
    const v = parseInt(localStorage.getItem(key) ?? '', 10);
    return isNaN(v) ? '' : v;
  } catch (e) { return ''; }
}
const minFps   = ref(loadSavedMin('minFps'));
const minWidth = ref(loadSavedMin('minWidth'));
watch(minFps,   (val) => { try { localStorage.setItem('minFps',   String(val ?? '')); } catch (e) {} });
watch(minWidth, (val) => { try { localStorage.setItem('minWidth', String(val ?? '')); } catch (e) {} });
const minFpsVal = computed(() => {
  const v = Number(minFps.value);
  if (minFps.value === '' || minFps.value === null || !isFinite(v) || v < 1) return null;
  return Math.min(30, Math.round(v));
});
const minWidthVal = computed(() => {
  const v = Number(minWidth.value);
  if (minWidth.value === '' || minWidth.value === null || !isFinite(v) || v < 100) return null;
  return Math.min(1280, Math.round(v));
});
// Ustawiane, gdy skrypt musiał skrócić czas — wtedy nie zwiększamy już parametrów "w górę",
// żeby nie wpaść w pętlę skracanie ↔ zwiększanie jakości.
let trimmedThisRun = false;
// FPS ustawione przez użytkownika na starcie konwersji = SUFIT przy dopasowywaniu "w górę".
// Dopasowanie do limitu rozmiaru może wtedy podbijać jakość i szerokość, ale nie zawyża FPS.
let fpsCeiling = null;

const isConverting    = ref(false);
const conversionStage = ref('');
const isFetching      = ref(false);
const error           = ref('');
const resultUrl       = ref(null);
const resultBlob      = ref(null);
const estimatedSize  = ref(null);
const sizeConfidence = ref(null);
// Osobny współczynnik korekcji dla każdego formatu — GIF/WebP/MP4 mają całkowicie
// inną charakterystykę kompresji, więc mieszanie ich w jednym współczynniku gwarantuje błędy.
const sizeEstimationCorrection = ref({ gif: 1.0, webp: 1.0, mp4: 1.0 });
const cachedFileData = ref(null);
const cachedUrl      = ref('');
const inputExt = ref('mp4');
const originalSize     = ref(null);
const originalWidth    = ref(null);
const originalHeight   = ref(null);
const originalFps      = ref(null);
const originalDuration = ref(null);

// Wynik konwersji – metadane
const resultWidth    = ref(0);
const resultHeight   = ref(0);
const resultDuration = ref(0);

// Crop
const cropEnabled = ref(false);
const cropTop     = ref(0);
const cropBottom  = ref(0);
const cropLeft    = ref(0);
const cropRight   = ref(0);
const syncVertical   = ref(true);
const syncHorizontal = ref(true);

// Flip / Transform
const flipHorizontal = ref(false);
const flipVertical   = ref(false);
const rotate90       = ref(0);

// Panel open states
const editPanelOpen     = ref(false);
const textPanelOpen     = ref(false);
const cropPanelOpen     = ref(true);
const transformPanelOpen = ref(false);

// Podgląd klatki
const previewFrame         = ref(null);
const previewNaturalWidth  = ref(0);
const previewNaturalHeight = ref(0);
const isLoadingPreview     = ref(false);

// Crop dragging state
const isCropDraggingActive = ref(false);
let cropDragStartX = 0;
let cropDragStartY = 0;
let cropDragStartLeft = 0;
let cropDragStartTop = 0;
let cropDragStartRight = 0;
let cropDragStartBottom = 0;
let suppressCropSync = false;

// Template refs
const previewImg     = ref(null);
const unifiedCanvas  = ref(null);
const previewWrapper = ref(null);
const fileInput      = ref(null);
const imageFileInput = ref(null);

let ffmpeg = null;
let lastFfmpegActivityAt = Date.now(); // aktualizowane przy każdym logu/postępie FFmpeg — używane do wykrywania zawieszenia silnika
let ffmpegGeneration = 0; // zwiększane przy każdym restarcie silnika — pozwala "zombie" pętlom (po fałszywym/prawdziwym zawieszeniu) same się przerwać zamiast dalej pisać do nowej instancji

// ---- PRZETWARZANIE WSADOWE (WIELE PLIKÓW / LINKÓW) ----
const jsonFileInput  = ref(null);
const batchFileInput = ref(null);
const batchItems           = ref([]); // { id, kind:'url'|'file', source, file?, label, status, errorMsg, resultBlob, resultName }
const batchPanelOpen       = ref(false);
const isBatchRunning       = ref(false);
const batchStopRequested   = ref(false);
const batchUseFullDuration = ref(true);
const batchIncludePhotos   = ref(false);
const batchDownloadAsZip   = ref(true);
const isDownloadingBatch   = ref(false);
const batchStatusMessage   = ref('');
const batchDoneCount  = computed(() => batchItems.value.filter(i => i.status === 'done').length);
const batchErrorCount = computed(() => batchItems.value.filter(i => i.status === 'error').length);
const batchHasErrors  = computed(() => batchErrorCount.value > 0);

// ---- SCHOWEK / CLIPBOARD ----
const clipboardOpen = ref(false);
const clipboardText = ref('');
const clipboardTextarea = ref(null);
const infoCopied = ref(false);
let textareaSelection = { start: 0, end: 0 };

function saveSelection() {
  if (clipboardTextarea.value) {
    textareaSelection.start = clipboardTextarea.value.selectionStart;
    textareaSelection.end = clipboardTextarea.value.selectionEnd;
  }
}

function insertToken(token) {
  const tokenStr = `{${token}}`;
  const start = textareaSelection.start;
  const end = textareaSelection.end;
  
  clipboardText.value = 
    clipboardText.value.slice(0, start) + 
    tokenStr + 
    clipboardText.value.slice(end);
  
  nextTick(() => {
    if (clipboardTextarea.value) {
      const newCursorPos = start + tokenStr.length;
      clipboardTextarea.value.selectionStart = newCursorPos;
      clipboardTextarea.value.selectionEnd = newCursorPos;
      clipboardTextarea.value.focus();
      textareaSelection.start = newCursorPos;
      textareaSelection.end = newCursorPos;
    }
  });
}

function generateComparisonText() {
  const srcSize = originalSize.value || 0;
  const convSize = resultBlob.value?.size || 0;
  const srcW = originalWidth.value || 0;
  const srcH = originalHeight.value || 0;
  const convW = resultWidth.value || 0;
  const convH = resultHeight.value || 0;
  const srcFpsVal = originalFps.value || 0;
  const convFpsVal = fps.value || 0;
  const srcDur = originalDuration.value || 0;
  const convDur = resultDuration.value || 0;

  // Rozmiar
  let sizeText = '';
  if (srcSize > 0 && convSize > 0) {
    const sizeDiffPct = Math.round(((convSize - srcSize) / srcSize) * 100);
    if (sizeDiffPct > 0) {
      sizeText = `${sizeDiffPct}% większy`;
    } else if (sizeDiffPct < 0) {
      sizeText = `${Math.abs(sizeDiffPct)}% mniejszy`;
    } else {
      sizeText = 'taki sam rozmiar';
    }
  } else {
    sizeText = '—';
  }

  // Wymiary (piksele)
  let dimText = '';
  const srcPixels = srcW * srcH;
  const convPixels = convW * convH;
  if (srcPixels > 0 && convPixels > 0) {
    const dimDiffPct = Math.round(((convPixels - srcPixels) / srcPixels) * 100);
    if (dimDiffPct > 0) {
      dimText = `${dimDiffPct}% większe`;
    } else if (dimDiffPct < 0) {
      dimText = `${Math.abs(dimDiffPct)}% mniejsze`;
    } else {
      dimText = 'takie same';
    }
  } else {
    dimText = '—';
  }

  // FPS
  let fpsText = '';
  if (srcFpsVal > 0 && convFpsVal > 0) {
    const fpsDiffPct = Math.round(((convFpsVal - srcFpsVal) / srcFpsVal) * 100);
    if (fpsDiffPct > 0) {
      fpsText = `${fpsDiffPct}% więcej`;
    } else if (fpsDiffPct < 0) {
      fpsText = `${Math.abs(fpsDiffPct)}% mniej`;
    } else {
      fpsText = 'tyle samo';
    }
  } else {
    fpsText = '—';
  }

  // Czas trwania
  let durText = '';
  if (srcDur > 0 && convDur > 0) {
    const durDiff = convDur - srcDur;
    if (Math.abs(durDiff) < 0.01) {
      durText = 'taki sam czas';
    } else if (durDiff > 0) {
      durText = `${durDiff.toFixed(2)} s dłużej`;
    } else {
      durText = `${Math.abs(durDiff).toFixed(2)} s krócej`;
    }
  } else {
    durText = '—';
  }

  const lines = [
    `!Format: ${outputFormat.value.toUpperCase()}`,
    `!Rozmiar: ${formatFileSize(convSize)} (${sizeText})`,
    `!Wymiary: ${convW}×${convH} px (${dimText})`,
    `!FPS: ${convFpsVal} (${fpsText})`,
    `!Czas trwania: ${convDur.toFixed(2)} s (${durText})`,
    `!% Kompresji: ${100 - quality.value}%`,
  ];
  return lines.join('\n');
}

function replaceTokens(text) {
  const replacements = {
    '{src_full}': `!Format: ${inputExt.value.toUpperCase()}\n!Rozmiar: ${formatFileSize(originalSize.value)}\n!Wymiary: ${originalWidth.value}×${originalHeight.value} px\n!FPS: ${originalFps.value}\n!Czas trwania: ${originalDuration.value?.toFixed(2)} s\n!% Kompresji: 0%`,
    '{conv_full}': `!Format: ${outputFormat.value.toUpperCase()}\n!Rozmiar: ${formatFileSize(resultBlob.value?.size || 0)}\n!Wymiary: ${resultWidth.value}×${resultHeight.value} px\n!FPS: ${fps.value}\n!Czas trwania: ${resultDuration.value?.toFixed(2)} s\n!% Kompresji: ${100 - quality.value}%`,
    '{conv_comparison}': generateComparisonText(),
    '{src_format}': inputExt.value.toUpperCase(),
    '{src_size}': formatFileSize(originalSize.value),
    '{src_dimensions}': `${originalWidth.value}×${originalHeight.value} px`,
    '{src_fps}': `${originalFps.value}`,
    '{src_duration}': `${originalDuration.value?.toFixed(2)} s`,
    '{src_link}': `[Link do źródła](${videoUrl.value.trim()})`,
    '{conv_format}': outputFormat.value.toUpperCase(),
    '{conv_size}': formatFileSize(resultBlob.value?.size || 0),
    '{conv_dimensions}': `${resultWidth.value}×${resultHeight.value} px`,
    '{conv_fps}': `${fps.value}`,
    '{conv_duration}': `${resultDuration.value?.toFixed(2)} s`,
    '{conv_compression}': `${100 - quality.value}%`,
  };

  let result = text;
  for (const [token, value] of Object.entries(replacements)) {
    result = result.replaceAll(token, value || '');
  }
  return result;
}

async function copyClipboard() {
  if (!clipboardText.value.trim()) {
    error.value = 'Schowek jest pusty. Dodaj treść przed skopiowaniem.';
    return;
  }

  const processedText = replaceTokens(clipboardText.value);
  
  try {
    await navigator.clipboard.writeText(processedText);
  } catch (e) {
    // Fallback dla przeglądarek/kontekstów bez dostępu do Clipboard API
    const ta = document.createElement('textarea');
    ta.value = processedText;
    ta.style.position = 'fixed';
    ta.style.opacity = '0';
    document.body.appendChild(ta);
    ta.select();
    document.execCommand('copy');
    document.body.removeChild(ta);
  }
  
  infoCopied.value = true;
  setTimeout(() => { infoCopied.value = false; }, 2000);
}

// ---- TEXT EDITOR STATE ----
const textInputRef = ref(null);
const showEmojiPicker = ref(false);
const activeCat = ref('Popularne');

const emojiCategories = [
  { name: 'Popularne', icon: '⭐', emojis: ['😂','😍','🔥','❤️','👍','😭','🙏','😊','🤣','💀','😎','🤔','💯','🎉','👀','😅','🥺','😩','😤','🤩','😇','🥰','😆','😋','🤗','😏','😒','😞','😠','🤬','😱','😨','😰','😥','😓','🤯','😳','🥵','🥶','😴','🤤','🤮','🤧','🥸','🤡','🤠'] },
  { name: 'Gest', icon: '👋', emojis: ['👋','🤚','✋','🖖','👌','🤌','🤏','✌️','🤞','🤟','🤘','🤙','👈','👉','👆','👇','☝️','👍','👎','✊','👊','🤛','🤜','👏','🙌','🤲','🙏','✍️','💅','🤳','💪','🦾','🖕','👐','🫶','🫂'] },
  { name: 'Natura', icon: '🌿', emojis: ['🌸','🌺','🌻','🌹','🌷','🌼','🌵','🎋','🎍','🍀','🌿','☘️','🍃','🍂','🍁','🍄','🌾','🌱','🌲','🌳','🌴','🪴','🌊','🌈','⭐','🌟','✨','💫','❄️','🔥','💧','🌙','☀️','⛅','🌤️','🌦️','⛈️','🌪️','🌫️'] },
  { name: 'Jedzenie', icon: '🍕', emojis: ['🍕','🍔','🌮','🌯','🍜','🍣','🍱','🍩','🍪','🎂','🍰','🍫','🍬','🍭','🍦','🥤','☕','🧋','🍺','🥂','🍷','🥃','🫖','🍵','🧃','🥛','🍶','🍾','🍸','🍹','🧉','🥃','🍻','🍮','🍯','🥞','🧈','🥓','🥚'] },
  { name: 'Aktywność', icon: '⚽', emojis: ['⚽','🏀','🏈','⚾','🎾','🏐','🏉','🥏','🎱','🏓','🏸','🏒','🥅','⛳','🏹','🎣','🤿','🎽','🎿','🛷','🥌','🎯','🪃','🏋️','🤸','⛹️','🤺','🏇','🧘','🏊','🚴','🏄','🤽','🧗','🚵','🤼','🤾','🏌️','🏂'] },
  { name: 'Obiekty', icon: '💡', emojis: ['💡','📱','💻','🖥️','⌨️','🖱️','🖨️','📷','📸','🎥','📽️','🎬','📺','📻','📡','🔊','🎵','🎶','🎸','🎹','🥁','🎺','🎻','🪗','🎷','🎤','🎧','📝','✏️','🖊️','🖋️','✒️','📚','📖','🔍','🔎','🔬','🔭','💊','💉'] },
  { name: 'Symbole', icon: '❤️', emojis: ['❤️','🧡','💛','💚','💙','💜','🖤','🤍','🤎','❤️‍🔥','💔','❣️','💕','💞','💓','💗','💖','💘','💝','💟','☮️','✝️','☯️','🕉️','✡️','🔯','🕎','☸️','🛐','⛎','♈','♉','♊','♋','♌','♍','♎','♏','♐','♑'] },
  { name: 'Flagi', icon: '🏳️', emojis: ['🏳️','🏴','🚩','🏁','🏳️‍🌈','🏳️‍⚧️','🏴‍☠️','🇵🇱','🇺🇸','🇬🇧','🇩🇪','🇫🇷','🇪🇸','🇮🇹','🇧🇷','🇯🇵','🇰🇷','🇨🇳','🇷🇺','🇮🇳','🇨🇦','🇦🇺','🇲🇽','🇸🇦','🇿🇦','🇳🇱','🇧🇪','🇸🇪','🇳🇴','🇩🇰','🇫🇮','🇨🇭','🇦🇹','🇵🇹','🇬🇷'] },
];

const currentEmojis = computed(() => {
  const cat = emojiCategories.find(c => c.name === activeCat.value);
  return cat ? cat.emojis : [];
});

function toggleEmojiPicker() {
  showEmojiPicker.value = !showEmojiPicker.value;
}

function insertEmoji(emoji) {
  if (!activeOverlay.value || activeOverlay.value.type !== 'text') return;
  activeOverlay.value.text += emoji;
  redrawPreviewOverlay();
}

// ---- UNIWERSALNE NAKŁADKI ----
const overlays = ref([createTextOverlay(0.5)]);
const activeOverlayIdx = ref(0);
const activeOverlay = computed(() => overlays.value[activeOverlayIdx.value] || null);

function createTextOverlay(yPct = 0.5) {
  return {
    type: 'text',
    text: '',
    fontFamily: 'Impact',
    fontSize: 100,
    color: '#ffffff',
    shadowColor: '#000000',
    strokeWidth: 2,
    bold: false,
    italic: false,
    underline: false,
    shadow: true,
    rotation: 0,
    opacity: 1,
    xPct: 0.5,
    yPct,
  };
}

function addTextOverlay() {
  if (overlays.value.length >= 10) return;
  const newYPct = Math.min(0.95, 0.2 + (overlays.value.length * 0.08));
  overlays.value.push(createTextOverlay(newYPct));
  activeOverlayIdx.value = overlays.value.length - 1;
  nextTick(redrawPreviewOverlay);
}

// ---- IMAGE OVERLAY ----
const imageElCache = new Map();

function getOrLoadImageEl(src, onLoaded) {
  if (!src) return null;
  const cached = imageElCache.get(src);
  if (cached && cached.complete && cached.naturalWidth > 0) return cached;
  if (cached) return null;
  const img = new Image();
  img.onload = () => { if (onLoaded) onLoaded(); };
  img.src = src;
  imageElCache.set(src, img);
  return null;
}

function preloadOverlayImages() {
  const pending = [];
  for (const item of overlays.value) {
    if (item.type !== 'image' || !item.imageSrc) continue;
    const cached = imageElCache.get(item.imageSrc);
    if (cached && cached.complete && cached.naturalWidth > 0) continue;
    pending.push(new Promise((resolve) => {
      const img = new Image();
      img.onload = () => { imageElCache.set(item.imageSrc, img); resolve(); };
      img.onerror = () => resolve();
      img.src = item.imageSrc;
    }));
  }
  return Promise.all(pending);
}

function computeAutoOverlayScale(naturalWidth, naturalHeight) {
  const frameWidth = previewWrapper.value?.clientWidth || previewNaturalWidth.value || 400;
  const targetWidth = frameWidth * 0.35;
  const longestSide = Math.max(naturalWidth, naturalHeight) || 1;
  return Math.min(3, Math.max(0.02, targetWidth / longestSide));
}

function addImageOverlay(file) {
  if (overlays.value.length >= 10) return;
  const imageSrc = URL.createObjectURL(file);
  const img = new Image();
  img.onload = () => {
    const newYPct = Math.min(0.95, 0.2 + (overlays.value.length * 0.08));
    imageElCache.set(imageSrc, img);
    overlays.value.push({
      type: 'image',
      imageSrc,
      imageNaturalWidth: img.naturalWidth,
      imageNaturalHeight: img.naturalHeight,
      scale: computeAutoOverlayScale(img.naturalWidth, img.naturalHeight),
      rotation: 0,
      opacity: 1,
      xPct: 0.5,
      yPct: newYPct,
    });
    activeOverlayIdx.value = overlays.value.length - 1;
    nextTick(redrawPreviewOverlay);
  };
  img.onerror = () => URL.revokeObjectURL(imageSrc);
  img.src = imageSrc;
}

function replaceActiveOverlayImage(file) {
  if (!activeOverlay.value || activeOverlay.value.type !== 'image') return;
  const imageSrc = URL.createObjectURL(file);
  const img = new Image();
  img.onload = () => {
    const target = activeOverlay.value;
    if (!target) { URL.revokeObjectURL(imageSrc); return; }
    const oldSrc = target.imageSrc;
    imageElCache.set(imageSrc, img);
    target.imageSrc = imageSrc;
    target.imageNaturalWidth = img.naturalWidth;
    target.imageNaturalHeight = img.naturalHeight;
    target.scale = computeAutoOverlayScale(img.naturalWidth, img.naturalHeight);
    if (oldSrc) { URL.revokeObjectURL(oldSrc); imageElCache.delete(oldSrc); }
    nextTick(redrawPreviewOverlay);
  };
  img.onerror = () => URL.revokeObjectURL(imageSrc);
  img.src = imageSrc;
}

function removeOverlay() {
  if (overlays.value.length > 1) {
    const removed = overlays.value.splice(activeOverlayIdx.value, 1)[0];
    if (removed.type === 'image' && removed.imageSrc) {
      URL.revokeObjectURL(removed.imageSrc);
      imageElCache.delete(removed.imageSrc);
    }
    activeOverlayIdx.value = Math.min(activeOverlayIdx.value, overlays.value.length - 1);
    nextTick(redrawPreviewOverlay);
  }
}

const imageUploadMode = ref('add');

function openAddImagePicker() {
  imageUploadMode.value = 'add';
  imageFileInput.value?.click();
}

function openReplaceImagePicker() {
  imageUploadMode.value = 'replace';
  imageFileInput.value?.click();
}

function handleImageFileUpload(event) {
  const file = event.target.files[0];
  if (!file) { event.target.value = ''; return; }
  if (imageUploadMode.value === 'replace') {
    replaceActiveOverlayImage(file);
  } else {
    addImageOverlay(file);
  }
  event.target.value = '';
}

// ---- DRAG STATE (overlays + crop) ----
let dragTextIdx = null;
let dragStartClientX = 0;
let dragStartClientY = 0;
let dragStartXPct = 0;
let dragStartYPct = 0;

function hitTestOverlay(clientX, clientY) {
  const c = unifiedCanvas.value;
  if (!c) return -1;
  const bounds = c.getBoundingClientRect();
  const px = (clientX - bounds.left) / bounds.width;
  const py = (clientY - bounds.top) / bounds.height;
  const cw = c.width;
  const ch = c.height;

  for (let i = overlays.value.length - 1; i >= 0; i--) {
    const item = overlays.value[i];
    if (item.type === 'text' && !item.text.trim()) continue;
    if (item.type === 'image' && !item.imageSrc) continue;

    const cx = item.xPct * cw;
    const cy = item.yPct * ch;
    const dx = (px * cw) - cx;
    const dy = (py * ch) - cy;

    if (item.type === 'text') {
      const estW = item.fontSize * item.text.length * 0.6 + 20;
      const estH = item.fontSize + 10;
      if (Math.abs(dx) < estW / 2 && Math.abs(dy) < estH / 2) return i;
    } else {
      const scaledW = item.imageNaturalWidth * item.scale;
      const scaledH = item.imageNaturalHeight * item.scale;
      if (Math.abs(dx) < scaledW / 2 && Math.abs(dy) < scaledH / 2) return i;
    }
  }
  return -1;
}

function hitTestCrop(clientX, clientY) {
  const c = unifiedCanvas.value;
  const img = previewImg.value;
  if (!c || !img || !img.complete) return false;
  const hasCrop = (cropTop.value || cropBottom.value || cropLeft.value || cropRight.value);
  if (!hasCrop) return false;

  const bounds = c.getBoundingClientRect();
  const px = clientX - bounds.left;
  const py = clientY - bounds.top;

  const scaleX = c.width / img.naturalWidth;
  const scaleY = c.height / img.naturalHeight;
  const x = cropLeft.value * scaleX;
  const y = cropTop.value * scaleY;
  const w = c.width - (cropLeft.value + cropRight.value) * scaleX;
  const h = c.height - (cropTop.value + cropBottom.value) * scaleY;

  return px >= x && px <= x + w && py >= y && py <= y + h;
}

function onCanvasMouseDown(e) {
  const idx = hitTestOverlay(e.clientX, e.clientY);
  if (idx >= 0) {
    dragTextIdx = idx;
    activeOverlayIdx.value = idx;
    dragStartClientX = e.clientX;
    dragStartClientY = e.clientY;
    dragStartXPct = overlays.value[idx].xPct;
    dragStartYPct = overlays.value[idx].yPct;
    return;
  }
  // Check crop drag
  if (hitTestCrop(e.clientX, e.clientY)) {
    isCropDraggingActive.value = true;
    cropDragStartX = e.clientX;
    cropDragStartY = e.clientY;
    cropDragStartLeft = cropLeft.value;
    cropDragStartTop = cropTop.value;
    cropDragStartRight = cropRight.value;
    cropDragStartBottom = cropBottom.value;
  }
}

function onCanvasMouseMove(e) {
  if (dragTextIdx !== null) {
    const c = unifiedCanvas.value;
    if (!c) return;
    const bounds = c.getBoundingClientRect();
    const dx = (e.clientX - dragStartClientX) / bounds.width;
    const dy = (e.clientY - dragStartClientY) / bounds.height;
    overlays.value[dragTextIdx].xPct = Math.max(0, Math.min(1, dragStartXPct + dx));
    overlays.value[dragTextIdx].yPct = Math.max(0, Math.min(1, dragStartYPct + dy));
    redrawPreviewOverlay();
    return;
  }
  if (isCropDraggingActive.value) {
    const c = unifiedCanvas.value;
    const img = previewImg.value;
    if (!c || !img) return;
    const bounds = c.getBoundingClientRect();
    const scaleX = img.naturalWidth / bounds.width;
    const scaleY = img.naturalHeight / bounds.height;
    const dxNative = (e.clientX - cropDragStartX) * scaleX;
    const dyNative = (e.clientY - cropDragStartY) * scaleY;

    const maxDx = cropDragStartRight;
    const minDx = -cropDragStartLeft;
    const maxDy = cropDragStartBottom;
    const minDy = -cropDragStartTop;

    const clampedDx = Math.max(minDx, Math.min(maxDx, dxNative));
    const clampedDy = Math.max(minDy, Math.min(maxDy, dyNative));

    suppressCropSync = true;
    cropLeft.value = Math.round(cropDragStartLeft + clampedDx);
    cropTop.value = Math.round(cropDragStartTop + clampedDy);
    cropRight.value = Math.round(cropDragStartRight - clampedDx);
    cropBottom.value = Math.round(cropDragStartBottom - clampedDy);
    suppressCropSync = false;
    nextTick(redrawPreviewOverlay);
  }
}

function onCanvasMouseUp() {
  dragTextIdx = null;
  isCropDraggingActive.value = false;
}

function onCanvasTouchStart(e) {
  const touch = e.touches[0];
  const idx = hitTestOverlay(touch.clientX, touch.clientY);
  if (idx >= 0) {
    dragTextIdx = idx;
    activeOverlayIdx.value = idx;
    dragStartClientX = touch.clientX;
    dragStartClientY = touch.clientY;
    dragStartXPct = overlays.value[idx].xPct;
    dragStartYPct = overlays.value[idx].yPct;
    return;
  }
  if (hitTestCrop(touch.clientX, touch.clientY)) {
    isCropDraggingActive.value = true;
    cropDragStartX = touch.clientX;
    cropDragStartY = touch.clientY;
    cropDragStartLeft = cropLeft.value;
    cropDragStartTop = cropTop.value;
    cropDragStartRight = cropRight.value;
    cropDragStartBottom = cropBottom.value;
  }
}

function onCanvasTouchMove(e) {
  const touch = e.touches[0];
  if (dragTextIdx !== null) {
    const c = unifiedCanvas.value;
    if (!c) return;
    const bounds = c.getBoundingClientRect();
    const dx = (touch.clientX - dragStartClientX) / bounds.width;
    const dy = (touch.clientY - dragStartClientY) / bounds.height;
    overlays.value[dragTextIdx].xPct = Math.max(0, Math.min(1, dragStartXPct + dx));
    overlays.value[dragTextIdx].yPct = Math.max(0, Math.min(1, dragStartYPct + dy));
    redrawPreviewOverlay();
    return;
  }
  if (isCropDraggingActive.value) {
    const c = unifiedCanvas.value;
    const img = previewImg.value;
    if (!c || !img) return;
    const bounds = c.getBoundingClientRect();
    const scaleX = img.naturalWidth / bounds.width;
    const scaleY = img.naturalHeight / bounds.height;
    const dxNative = (touch.clientX - cropDragStartX) * scaleX;
    const dyNative = (touch.clientY - cropDragStartY) * scaleY;

    const maxDx = cropDragStartRight;
    const minDx = -cropDragStartLeft;
    const maxDy = cropDragStartBottom;
    const minDy = -cropDragStartTop;

    const clampedDx = Math.max(minDx, Math.min(maxDx, dxNative));
    const clampedDy = Math.max(minDy, Math.min(maxDy, dyNative));

    suppressCropSync = true;
    cropLeft.value = Math.round(cropDragStartLeft + clampedDx);
    cropTop.value = Math.round(cropDragStartTop + clampedDy);
    cropRight.value = Math.round(cropDragStartRight - clampedDx);
    cropBottom.value = Math.round(cropDragStartBottom - clampedDy);
    suppressCropSync = false;
    nextTick(redrawPreviewOverlay);
  }
}

function onCanvasTouchEnd() {
  dragTextIdx = null;
  isCropDraggingActive.value = false;
}

// ---- UNIFIED CANVAS DRAW ----
function redrawPreviewOverlay() {
  const canvas = unifiedCanvas.value;
  const img = previewImg.value;
  if (!canvas || !img || !img.complete || img.naturalWidth === 0) return;

  const dw = previewWrapper.value?.clientWidth || img.naturalWidth;
  const scale = dw / img.naturalWidth;
  const dh = img.naturalHeight * scale;

  canvas.width = dw;
  canvas.height = dh;

  const ctx = canvas.getContext('2d');
  ctx.clearRect(0, 0, dw, dh);

  // Apply flip/rotate to preview
  ctx.save();
  if (flipHorizontal.value || flipVertical.value || rotate90.value !== 0) {
    ctx.translate(dw / 2, dh / 2);
    if (rotate90.value === 90) ctx.rotate(Math.PI / 2);
    else if (rotate90.value === 180) ctx.rotate(Math.PI);
    else if (rotate90.value === 270) ctx.rotate(-Math.PI / 2);
    ctx.scale(flipHorizontal.value ? -1 : 1, flipVertical.value ? -1 : 1);
    ctx.translate(-dw / 2, -dh / 2);
  }
  ctx.drawImage(img, 0, 0, dw, dh);
  ctx.restore();

  const hasCrop = (cropTop.value || cropBottom.value || cropLeft.value || cropRight.value);
  if (hasCrop) {
    const scaleX = dw / img.naturalWidth;
    const scaleY = dh / img.naturalHeight;
    const x = cropLeft.value * scaleX;
    const y = cropTop.value * scaleY;
    const w = dw - (cropLeft.value + cropRight.value) * scaleX;
    const h = dh - (cropTop.value + cropBottom.value) * scaleY;

    ctx.fillStyle = 'rgba(0,0,0,0.55)';
    ctx.fillRect(0, 0, dw, y);
    ctx.fillRect(0, y + h, dw, dh - y - h);
    ctx.fillRect(0, y, x, h);
    ctx.fillRect(x + w, y, dw - x - w, h);

    ctx.strokeStyle = 'rgba(255,255,255,0.85)';
    ctx.lineWidth = 1.5;
    ctx.strokeRect(x, y, w, h);

    const cs = 14;
    ctx.strokeStyle = '#ffffff';
    ctx.lineWidth = 3;
    ctx.lineJoin = 'miter';
    const corners = [
      [x, y+cs, x, y, x+cs, y],
      [x+w-cs, y, x+w, y, x+w, y+cs],
      [x, y+h-cs, x, y+h, x+cs, y+h],
      [x+w-cs, y+h, x+w, y+h, x+w, y+h-cs],
    ];
    for (const [ax, ay, mx, my, bx, by] of corners) {
      ctx.beginPath(); ctx.moveTo(ax,ay); ctx.lineTo(mx,my); ctx.lineTo(bx,by); ctx.stroke();
    }

    // Move indicator
    if (isCropDraggingActive.value) {
      ctx.fillStyle = 'rgba(255,255,255,0.7)';
      ctx.font = '12px sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('✥', x + w/2, y + h/2);
    }
  }

  for (let i = 0; i < overlays.value.length; i++) {
    const item = overlays.value[i];
    if (item.type === 'text' && !item.text.trim()) continue;
    if (item.type === 'image' && !item.imageSrc) continue;

    const tx = item.xPct * dw;
    const ty = item.yPct * dh;

    ctx.save();
    ctx.translate(tx, ty);
    ctx.rotate((item.rotation * Math.PI) / 180);
    ctx.globalAlpha = item.opacity;

    if (item.type === 'text') {
      let fontStr = '';
      if (item.italic) fontStr += 'italic ';
      if (item.bold) fontStr += 'bold ';
      fontStr += `${item.fontSize}px "${item.fontFamily}"`;
      ctx.font = fontStr;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';

      if (item.shadow) {
        ctx.shadowColor = item.shadowColor;
        ctx.shadowBlur = 4;
        ctx.shadowOffsetX = 2;
        ctx.shadowOffsetY = 2;
      } else {
        ctx.shadowColor = 'transparent';
        ctx.shadowBlur = 0;
      }

      if (item.strokeWidth > 0) {
        ctx.strokeStyle = item.shadowColor;
        ctx.lineWidth = item.strokeWidth * 2;
        ctx.lineJoin = 'round';
        ctx.strokeText(item.text, 0, 0);
      }

      ctx.fillStyle = item.color;
      ctx.fillText(item.text, 0, 0);

      if (item.underline) {
        const metrics = ctx.measureText(item.text);
        const tw = metrics.width;
        const uy = item.fontSize * 0.1;
        ctx.strokeStyle = item.color;
        ctx.lineWidth = Math.max(1, item.fontSize * 0.05);
        ctx.shadowColor = 'transparent'; ctx.shadowBlur = 0;
        ctx.beginPath(); ctx.moveTo(-tw/2, uy); ctx.lineTo(tw/2, uy); ctx.stroke();
      }

      if (i === activeOverlayIdx.value) {
        ctx.font = fontStr;
        const metrics2 = ctx.measureText(item.text);
        const selW = metrics2.width + 12;
        const selH = item.fontSize + 8;
        ctx.strokeStyle = 'rgba(255,255,100,0.9)';
        ctx.lineWidth = 1.5;
        ctx.setLineDash([5, 3]);
        ctx.strokeRect(-selW/2, -selH/2, selW, selH);
        ctx.setLineDash([]);
      }
    } else if (item.type === 'image') {
      const imgEl = getOrLoadImageEl(item.imageSrc, redrawPreviewOverlay);
      if (imgEl) {
        const scaledW = item.imageNaturalWidth * item.scale;
        const scaledH = item.imageNaturalHeight * item.scale;
        ctx.drawImage(imgEl, -scaledW / 2, -scaledH / 2, scaledW, scaledH);
        if (i === activeOverlayIdx.value) {
          ctx.strokeStyle = 'rgba(255,255,100,0.9)';
          ctx.lineWidth = 1.5;
          ctx.setLineDash([5, 3]);
          ctx.strokeRect(-scaledW/2, -scaledH/2, scaledW, scaledH);
          ctx.setLineDash([]);
        }
      }
    }
    ctx.restore();
  }
}

function drawOverlaysOnCanvas(ctx, canvasWidth, canvasHeight) {
  for (const item of overlays.value) {
    if (item.type === 'text' && !item.text.trim()) continue;
    if (item.type === 'image' && !item.imageSrc) continue;

    const x = item.xPct * canvasWidth;
    const y = item.yPct * canvasHeight;

    ctx.save();
    ctx.translate(x, y);
    ctx.rotate((item.rotation * Math.PI) / 180);
    ctx.globalAlpha = item.opacity;

    if (item.type === 'text') {
      let fontStr = '';
      if (item.italic) fontStr += 'italic ';
      if (item.bold) fontStr += 'bold ';
      fontStr += `${item.fontSize}px "${item.fontFamily}"`;
      ctx.font = fontStr;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';

      if (item.shadow) {
        ctx.shadowColor = item.shadowColor;
        ctx.shadowBlur = 4;
        ctx.shadowOffsetX = 2;
        ctx.shadowOffsetY = 2;
      } else {
        ctx.shadowColor = 'transparent';
        ctx.shadowBlur = 0;
      }

      if (item.strokeWidth > 0) {
        ctx.strokeStyle = item.shadowColor;
        ctx.lineWidth = item.strokeWidth * 2;
        ctx.lineJoin = 'round';
        ctx.strokeText(item.text, 0, 0);
      }

      ctx.fillStyle = item.color;
      ctx.fillText(item.text, 0, 0);

      if (item.underline) {
        const metrics = ctx.measureText(item.text);
        const tw = metrics.width;
        const uy = item.fontSize * 0.1;
        ctx.strokeStyle = item.color;
        ctx.lineWidth = Math.max(1, item.fontSize * 0.05);
        ctx.shadowColor = 'transparent'; ctx.shadowBlur = 0;
        ctx.beginPath(); ctx.moveTo(-tw/2, uy); ctx.lineTo(tw/2, uy); ctx.stroke();
      }
    } else if (item.type === 'image') {
      const imgEl = getOrLoadImageEl(item.imageSrc, null);
      if (imgEl) {
        const scaledW = item.imageNaturalWidth * item.scale;
        const scaledH = item.imageNaturalHeight * item.scale;
        ctx.drawImage(imgEl, -scaledW / 2, -scaledH / 2, scaledW, scaledH);
      }
    }
    ctx.restore();
  }
}

// ---- TOGGLE PANEL ----
function toggleEditPanel() {
  editPanelOpen.value = !editPanelOpen.value;
  cropEnabled.value = editPanelOpen.value;
  if (editPanelOpen.value) {
    if (!previewFrame.value && videoUrl.value.trim() && !isLoadingPreview.value) {
      loadPreviewFrame();
    } else {
      nextTick(redrawPreviewOverlay);
    }
  } else {
    clearPreview();
  }
}

// ---- WEBP PARSER ----
function readUint24LE(view, offset) {
  return view.getUint8(offset) | (view.getUint8(offset+1) << 8) | (view.getUint8(offset+2) << 16);
}

function parseWebPMetadata(arrayBuffer) {
  const data = new Uint8Array(arrayBuffer);
  const view = new DataView(arrayBuffer);
  if (data.length < 12) return null;
  const riff = String.fromCharCode(...data.slice(0,4));
  const webp = String.fromCharCode(...data.slice(8,12));
  if (riff !== 'RIFF' || webp !== 'WEBP') return null;
  let offset = 12, w=0, h=0, duration=0, frameCount=0, hasAnimation=false;
  while (offset < data.length - 8) {
    const id = String.fromCharCode(...data.slice(offset, offset+4));
    const size = view.getUint32(offset+4, true);
    const paddedSize = size + (size & 1);
    const chunkStart = offset + 8;
    if (id === 'VP8X' && size >= 10) {
      hasAnimation = !!(data[chunkStart] & 0x02);
      w = readUint24LE(view, chunkStart+4) + 1;
      h = readUint24LE(view, chunkStart+7) + 1;
    } else if (id === 'ANMF' && size >= 16) {
      duration += readUint24LE(view, chunkStart+12);
      frameCount++;
    }
    offset = chunkStart + paddedSize;
  }
  if (!hasAnimation) frameCount = 1;
  return { width: w, height: h, duration: duration/1000, frameCount, hasAnimation };
}

// ---- RESET ----
function resetConversionState() {
  startTime.value = 0; endTime.value = 20;
  fps.value = DEFAULT_FPS; width.value = DEFAULT_WIDTH; quality.value = DEFAULT_QUALITY;
  cropEnabled.value = false;
  cropTop.value = 0; cropBottom.value = 0; cropLeft.value = 0; cropRight.value = 0;
  syncVertical.value = true; syncHorizontal.value = true;
  flipHorizontal.value = false; flipVertical.value = false; rotate90.value = 0;
  editPanelOpen.value = false;
  overlays.value = [createTextOverlay(0.5)];
  activeOverlayIdx.value = 0;
  showEmojiPicker.value = false;
  if (resultUrl.value) { URL.revokeObjectURL(resultUrl.value); resultUrl.value = null; resultBlob.value = null; }
  clearPreview();
  estimatedSize.value = null; sizeConfidence.value = null;
  inputExt.value = 'mp4';
  originalSize.value = null; originalWidth.value = null; originalHeight.value = null;
  originalFps.value = null; originalDuration.value = null;
  resultWidth.value = 0; resultHeight.value = 0; resultDuration.value = 0;
}

async function handleFileUpload(event) {
  if (isBatchRunning.value) return;
  const file = event.target.files[0];
  if (!file) return;
  resetConversionState();
  recordLink(videoUrl.value);
  isFetching.value = true; error.value = '';
  videoUrl.value = file.name;
  try {
    const arrayBuffer = await file.arrayBuffer();
    const fileData = new Uint8Array(arrayBuffer);
    cachedFileData.value = fileData; cachedUrl.value = file.name;
    const isWebP = file.name.toLowerCase().endsWith('.webp') || file.type === 'image/webp';
    const isGIF  = file.name.toLowerCase().endsWith('.gif')  || file.type === 'image/gif';
    inputExt.value = isWebP ? 'webp' : isGIF ? 'gif' : 'mp4';
    let metadata;
    if (isWebP) {
      metadata = parseWebPMetadata(fileData.buffer.slice(fileData.byteOffset, fileData.byteOffset+fileData.byteLength));
      if (!metadata) throw new Error('Nie udało się odczytać metadanych WebP.');
    } else {
      // GIF i MP4 — ffmpeg odczytuje metadane z obu formatów bezpośrednio
      metadata = await getVideoMetadata(fileData, inputExt.value);
    }
    originalSize.value = file.size; originalWidth.value = metadata.width; originalHeight.value = metadata.height;
    originalDuration.value = metadata.duration;
    originalFps.value = isWebP
      ? (metadata.duration > 0 ? Math.round((metadata.frameCount/metadata.duration)*10)/10 : metadata.frameCount)
      : metadata.fps;
    if (metadata.duration) endTime.value = metadata.duration;
    if (useOriginalWidth.value && metadata.width) width.value = metadata.width;
  } catch(e) { error.value = `Błąd ładowania pliku: ${e.message}`; }
  finally { isFetching.value = false; event.target.value = ''; }
}

function formatFileSize(bytes) {
  if (!bytes && bytes !== 0) return '—';
  if (bytes < 1024) return bytes + ' B';
  if (bytes < 1024*1024) return (bytes/1024).toFixed(1) + ' KB';
  return (bytes/(1024*1024)).toFixed(2) + ' MB';
}

const paramRefs = { startTime, endTime, fps, width };
const paramMin  = { startTime: 0, endTime: 0.5, fps: 1, width: 100 };
const paramMax  = { fps: 30, width: 1280 };
const paramStep = { startTime: 0.5, endTime: 0.5, fps: 1, width: 10 };

function adjust(field, delta) {
  if (field === 'width' && useOriginalWidth.value) return;
  const r = paramRefs[field]; const step = paramStep[field];
  let val = Math.round((r.value + delta) / step) * step;
  if (paramMin[field] !== undefined) val = Math.max(paramMin[field], val);
  if (paramMax[field] !== undefined) val = Math.min(paramMax[field], val);
  r.value = val;
}

const cropRefs = { cropTop, cropBottom, cropLeft, cropRight };
function adjustCrop(field, delta) { cropRefs[field].value = Math.max(0, cropRefs[field].value + delta); }
function resetCrop() { cropTop.value=0; cropBottom.value=0; cropLeft.value=0; cropRight.value=0; }

function buildVfFilter() {
  const parts = [];
  const cl = cropLeft.value||0, cr = cropRight.value||0, ct = cropTop.value||0, cb = cropBottom.value||0;
  if (cropEnabled.value && (cl+cr+ct+cb > 0)) parts.push(`crop=iw-${cl+cr}:ih-${ct+cb}:${cl}:${ct}`);
  if (flipHorizontal.value) parts.push('hflip');
  if (flipVertical.value) parts.push('vflip');
  if (rotate90.value === 90) parts.push('transpose=1');
  else if (rotate90.value === 180) parts.push('transpose=1,transpose=1');
  else if (rotate90.value === 270) parts.push('transpose=2');
  parts.push(`fps=${fps.value}`);
  parts.push(`scale=${width.value}:trunc(ow/a/2)*2`);
  return parts.join(',');
}

function mimeForFormat(fmt) {
  if (fmt === 'gif') return 'image/gif';
  if (fmt === 'webp') return 'image/webp';
  return 'video/mp4';
}

// Mapuje suwak Jakość (0-100, wyżej = lepiej) na CRF h264 (0-51, niżej = lepiej).
// Zachowuje tę samą "logikę" co przy GIF/WebP: wyższa jakość = większy plik.
function qualityToCrf() {
  return Math.round(51 - (quality.value / 100) * 33);
}

// Pasmo tolerancji dla fazy próbkowania — uznajemy parametry za wystarczająco dopasowane
// gdy estymata mieści się w 95–105% celu (5% marginesu w górę bo to tylko szacunek).
const SIZE_BAND_LO = 0.95;
const SIZE_BAND_HI = 1.05;

// Pasmo tolerancji dla finalnego pliku — musi być w 95–100% celu (nie może przekroczyć limitu).
const SIZE_FINAL_LO = 0.95;

// Szacowany narzut nagłówków/kontenerów per format (bajty).
// Przy krótkiej próbce ten stały narzut jest proporcjonalnie duży i zawyża
// ekstrapolację liniową — odejmujemy go przed skalowaniem, dodajemy raz na końcu.
const CONTAINER_OVERHEAD = { gif: 800, webp: 500, mp4: 5000 };

// Dostosowuje Szerokość / FPS / Jakość w stronę celu — w OBIE strony.
function adjustParamsToTarget(actualBytes, targetBytes, growing) {
  const ratio = targetBytes / actualBytes;

  // Dolne granice przy ZMNIEJSZANIU: minima ustawione przez użytkownika (puste = 100 px / 1 FPS).
  // Jeśli bieżąca wartość jest już poniżej minimum, nie zmniejszamy jej dalej.
  const wLow = Math.min(width.value, minWidthVal.value ?? 100);
  const fLow = Math.min(fps.value,   minFpsVal.value   ?? 1);

  // Szerokość i FPS stoją na minimach → jedyną dźwignią zostaje jakość.
  // Skalujemy ją mocniej niż w fazie zgrubnej (tam rozmiar rozkłada się na 3 parametry).
  if (!growing && width.value <= wLow && fps.value <= fLow && Math.abs(1 - ratio) >= 0.06) {
    if (quality.value <= 1) return false; // jakość wyczerpana → wywołujący skróci czas
    let q = Math.round(quality.value * Math.min(0.97, Math.pow(ratio, 0.6) * 0.97));
    if (q >= quality.value) q = quality.value - 1;
    quality.value = Math.max(1, q);
    return true;
  }
  
  // Gdy użytkownik ustawił minima: KOLEJNOŚĆ cięcia = najpierw FPS i szerokość (do swoich minimów),
  // dopiero potem jakość, na końcu czas. Jakość zostaje nietknięta, dopóki jest jeszcze z czego schodzić.
  if (!growing && (minFpsVal.value !== null || minWidthVal.value !== null) && (width.value > wLow || fps.value > fLow)) {
    const f = Math.pow(ratio * 0.97, 1 / 3); // rozmiar ~ szerokość² · FPS → każdy czynnik ~ pierwiastek 3. stopnia
    let nw = Math.max(wLow, Math.floor((width.value * f) / 10) * 10);
    let nf = Math.max(fLow, Math.floor(fps.value * f));
    if (nw >= width.value && width.value > wLow) nw = Math.max(wLow, width.value - 10);
    if (nf >= fps.value && fps.value > fLow) nf = Math.max(fLow, fps.value - 1);
    let moved = false;
    if (nw < width.value) { width.value = nw; moved = true; }
    if (nf < fps.value)   { fps.value = nf;   moved = true; }
    if (moved) return true;
  }

  // FAZA SUPER-PRECYZYJNA (różnica < 6%): tylko jakość ±2–3 punkty
  if (Math.abs(1 - ratio) < 0.06) {
    const delta = ratio > 1.03 ? 3 : 2;
    if (growing) {
      const newQuality = Math.min(100, quality.value + delta);
      if (newQuality !== quality.value) { quality.value = newQuality; return true; }
    } else {
      const newQuality = Math.max(1, quality.value - delta);
      if (newQuality !== quality.value) { quality.value = newQuality; return true; }
    }
    return false;
  }

  // FAZA PRECYZYJNA (różnica 6–15%): jakość + szerokość ±1–2 px równolegle, FPS jako ostatni
  if (Math.abs(1 - ratio) < 0.15) {
    const fineRatio = 1 + (ratio - 1) * 1.0;
    const cutRatio  = fineRatio * 0.96;

    if (growing) {
      let newQuality = Math.round(quality.value * fineRatio);
      if (newQuality === quality.value && quality.value < 100) newQuality += 1;
      if (newQuality > 100) newQuality = 100;

      const wDelta  = ratio > 1.08 ? 2 : 1;
      const newWidth = Math.min(1280, width.value + wDelta);

      let changed = false;
      if (newQuality !== quality.value) { quality.value = newQuality; changed = true; }
      if (newWidth   !== width.value)   { width.value   = newWidth;   changed = true; }
      if (changed) return true;

      // Fallback: jakość i szerokość wyczerpane → FPS
      let newFps = Math.round(fps.value * fineRatio);
      if (newFps === fps.value && fps.value < (fpsCeiling ?? 30)) newFps += 1;
      if (newFps <= (fpsCeiling ?? 30) && newFps !== fps.value) { fps.value = newFps; return true; }
    } else {
      let newQuality = Math.round(quality.value * cutRatio);
      if (newQuality === quality.value && quality.value > 1) newQuality -= 1;
      if (newQuality < 1) newQuality = 1;

      const wDelta  = ratio < 0.92 ? 2 : 1;
      const newWidth = Math.max(wLow, width.value - wDelta);

      let changed = false;
      if (newQuality !== quality.value) { quality.value = newQuality; changed = true; }
      if (newWidth   !== width.value)   { width.value   = newWidth;   changed = true; }
      if (changed) return true;

      // Fallback: jakość i szerokość wyczerpane → FPS
      let newFps = Math.round(fps.value * cutRatio);
      if (newFps === fps.value && fps.value > fLow) newFps -= 1;
      newFps = Math.max(fLow, newFps);
      if (newFps >= 1 && newFps !== fps.value) { fps.value = newFps; return true; }
    }
  } 
  // FAZA 2: Zgrubne zmiany (gdy jesteśmy daleko od celu)
  else {
      // Skalujemy wszystko naraz, ale używamy pierwiastka 4-tego stopnia (0.25).
      // Wynika to z matematyki: pow(width, 2) * fps * quality = wpływ x^4 na finalny rozmiar.
      const rawFactor = Math.pow(ratio, 0.25);
      
      let factor;
      if (growing) {
          factor = 1 + (rawFactor - 1) * 0.80; // lekko tłumione w górę
      } else {
          factor = (1 + (rawFactor - 1) * 0.85) * 0.95; // 5% margines w dół
      }

      let newWidth   = Math.min(1280, Math.max(growing ? 100 : wLow, Math.round((width.value * factor) / 10) * 10));
      let newFps     = Math.min(growing ? Math.max(fps.value, fpsCeiling ?? 30) : 30, Math.max(growing ? 1   : fLow, Math.round(fps.value * factor)));
      let newQuality = Math.min(100,  Math.max(1,   Math.round(quality.value * factor)));
      
      let changed = false;
      if (newWidth !== width.value) { width.value = newWidth; changed = true; }
      if (newFps !== fps.value) { fps.value = newFps; changed = true; }
      if (newQuality !== quality.value) { quality.value = newQuality; changed = true; }
      
      if (changed) return true;
      
      // Zabezpieczenie na wypadek dziwnych zaokrągleń
      if (growing) {
          if (quality.value < 100) { quality.value += 2; return true; }
          if (fps.value < (fpsCeiling ?? 30)) { fps.value += 1; return true; }
          if (width.value < 1280) { width.value += 10; return true; }
      } else {
          if (quality.value > 1) { quality.value = Math.max(1, quality.value - 2); return true; }
          if (fps.value > fLow) { fps.value -= 1; return true; }
          if (width.value > wLow) { width.value = Math.max(wLow, width.value - 10); return true; }
      }
  }
  return false;
}

// OSTATNIA dźwignia: gdy FPS, szerokość i jakość są wyczerpane (minima / granice), a plik
// nadal przekracza limit — skracamy czas (przesuwamy Koniec w stronę Startu).
// Rozmiar jest w przybliżeniu proporcjonalny do czasu trwania; 3% zapasu na narzut kontenera.
function trimDurationToTarget(actualBytes, targetBytes) {
  const MIN_DURATION = 0.5;
  const duration = endTime.value - startTime.value;
  if (!(duration > MIN_DURATION) || !(actualBytes > 0)) return false;
  let newDur = Math.floor(duration * (targetBytes / actualBytes) * 0.97 * 10) / 10;
  if (newDur >= duration) newDur = duration - 0.1;
  newDur = Math.max(MIN_DURATION, newDur);
  if (newDur >= duration) return false;
  endTime.value = Math.round((startTime.value + newDur) * 100) / 100;
  trimmedThisRun = true;
  return true;
}

function clearPreview() {
  if (previewFrame.value) { URL.revokeObjectURL(previewFrame.value); previewFrame.value = null; }
  previewNaturalWidth.value = 0; previewNaturalHeight.value = 0;
}

// ---- DARK MODE ----
const isDarkMode = ref(false);

function applyDarkModeClass() {
  document.documentElement.classList.toggle('dark-mode', isDarkMode.value);
}

function toggleDarkMode() {
  isDarkMode.value = !isDarkMode.value;
}

watch(isDarkMode, (val) => {
  applyDarkModeClass();
  try { localStorage.setItem('animconverter-theme', val ? 'dark' : 'light'); } catch (e) {}
});

// ---- FFmpeg INIT ----
// Tworzy i ładuje nową instancję FFmpeg.wasm. Wydzielone do osobnej funkcji, żeby
// móc ją ponownie wywołać w trakcie działania aplikacji (np. po awarii silnika
// podczas długiego przetwarzania wsadowego — patrz restartFfmpegEngine()).
async function initFFmpeg() {
  const inst = new FFmpeg();
  inst.on('log', ({ message }) => {
    lastFfmpegActivityAt = Date.now();
    console.log(message);
  });
  inst.on('progress', () => {
    lastFfmpegActivityAt = Date.now();
  });
  const baseURL = 'https://unpkg.com/@ffmpeg/core@0.12.6/dist/esm';
  await inst.load({
    coreURL: await toBlobURL(`${baseURL}/ffmpeg-core.js`, 'text/javascript'),
    wasmURL: await toBlobURL(`${baseURL}/ffmpeg-core.wasm`, 'application/wasm'),
  });
  return inst;
}

onMounted(async () => {
  try {
    const savedTheme = localStorage.getItem('animconverter-theme');
    if (savedTheme) {
      isDarkMode.value = savedTheme === 'dark';
    } else {
      isDarkMode.value = false;
    }
  } catch (e) {}
  applyDarkModeClass();

  // Load clipboard from localStorage
  try {
    const savedClipboard = localStorage.getItem('animconverter-clipboard');
    if (savedClipboard) {
      clipboardText.value = savedClipboard;
    }
  } catch (e) {}

  try {
    ffmpeg = await initFFmpeg();
  } catch (err) {
    console.error('Błąd ładowania FFmpeg:', err);
    error.value = 'Nie udało się załadować silnika FFmpeg. Odśwież stronę.';
  }
});

// Save clipboard to localStorage on change
watch(clipboardText, (newText) => {
  try {
    localStorage.setItem('animconverter-clipboard', newText);
  } catch (e) {}
});

// ---- ZAWARTOŚĆ LINKU ----
// { url, photos: [{ blob, name, preview }], videos: [adres mp4] } dla ostatnio sprawdzonego linku.
const linkMedia = ref(null);
const currentMedia = computed(() => (linkMedia.value?.url === videoUrl.value.trim() ? linkMedia.value : null));
const isPhotoOnlyLink = computed(() => !!currentMedia.value?.photos.length && !currentMedia.value.videos.length);

const selectedPhotos = computed(() => currentMedia.value?.photos.filter(p => p.selected) || []);
function selectPhotos(selected) {
  currentMedia.value?.photos.forEach(p => { p.selected = selected; });
}

function isDirectPhotoUrl(url) {
  return /^https?:\/\/pbs\.twimg\.com\/media\//i.test(url) || /^https?:\/\/[^?#]+\.(jpe?g|png)([?#]|$)/i.test(url);
}

async function downloadPhoto(url, index) {
  let res = await fetch(url).catch(() => null);
  if (!res?.ok && url.startsWith('https://pbs.twimg.com/')) {
    res = await fetch(`/api/download?url=${encodeURIComponent(url)}&photo=true`).catch(() => null);
  }
  if (!res?.ok) throw new Error('Nie udało się pobrać zdjęcia z tego linku.');
  const blob = await res.blob();
  if (!blob.type.startsWith('image/')) throw new Error('Link nie zwrócił zdjęcia.');
  const ext = blob.type.split('/')[1].replace('jpeg', 'jpg');
  const base = new URL(url).pathname.split('/').pop().replace(/\.[^.]+$/, '').replace(/[^a-zA-Z0-9_-]/g, '_').slice(0, 60);
  return { blob, name: `temp_file${base}_${index + 1}.${ext}`, preview: URL.createObjectURL(blob), selected: true };
}

// Dlaczego ostatnio nie udało się odczytać listy mediów (pokazywane, gdy zawiedzie też pobieranie wideo).
let linkInfoError = '';

// Sprawdza, co kryje się w linku. null = zwykły link do wideo (dotychczasowa obsługa).
async function inspectLink(url) {
  let items = null;
  linkInfoError = '';
  if (isDirectPhotoUrl(url)) {
    items = [{ type: 'photo', url }];
  } else if (extractTweetId(url)) {
    const res = await fetch(`/api/download?url=${encodeURIComponent(url)}&info=true`).catch(() => null);
    const data = await res?.json().catch(() => null);
    if (res?.ok) items = data?.media || null;
    else linkInfoError = data?.details || `HTTP ${res?.status ?? 'brak połączenia'}`;
  }
  if (!items?.length) return null;
  const photos = await Promise.all(items.filter(i => i.type === 'photo').map((i, n) => downloadPhoto(i.url, n)));
  return { url, photos, videos: items.filter(i => i.type === 'video').map(i => i.url) };
}

// Sprawdza link i od razu pobiera pierwszy film, zapamiętując go pod adresem posta.
// Zwraca dane filmu albo null, gdy w linku są same zdjęcia.
async function loadLink(url) {
  const trimmed = url.trim();
  // Miniatur używanych jeszcze przez kolejkę wsadową nie zwalniamy.
  const queued = new Set(batchItems.value.flatMap(i => (i.files || []).map(p => p.preview)));
  linkMedia.value?.photos.forEach(p => { if (!queued.has(p.preview)) URL.revokeObjectURL(p.preview); });
  linkMedia.value = null;
  const media = await inspectLink(trimmed);
  linkMedia.value = media;
  if (media && !media.videos.length) return null;
  let fileData;
  try {
    fileData = await fetchVideo(media ? media.videos[0] : trimmed);
  } catch (e) {
    if (media || !linkInfoError) throw e;
    throw new Error(`${e.message}. Nie udało się też odczytać zdjęć z posta (${linkInfoError}).`);
  }
  cachedUrl.value = trimmed;
  return fileData;
}

function saveFile({ blob, name }) {
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = name;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  setTimeout(() => URL.revokeObjectURL(link.href), 10000);
}

// Kilka plików = kilka osobnych pobrań, z krótką przerwą, żeby przeglądarka żadnego nie zgubiła.
async function saveFiles(files) {
  for (let i = 0; i < files.length; i++) {
    saveFile(files[i]);
    if (i < files.length - 1) await new Promise(resolve => setTimeout(resolve, 400));
  }
}

function newUrlItem(source, label) {
  return { id: genBatchId(), kind: 'url', source, label, status: 'pending', errorMsg: '', resultBlob: null, resultName: '', files: [] };
}

function queueExtraVideos() {
  const queued = new Set(batchItems.value.map(i => i.source));
  const added = currentMedia.value.videos.slice(1)
    .filter(u => !queued.has(u))
    .map((u, n) => newUrlItem(u, `Film ${n + 2} z posta 🎬`));
  batchItems.value = [...batchItems.value, ...added];
  batchPanelOpen.value = true;
}

// ---- FETCH VIDEO ----
async function fetchVideo(url) {
  const trimmed = url.trim();
  if (cachedUrl.value === trimmed && cachedFileData.value) return new Uint8Array(cachedFileData.value.slice().buffer);
  const needsProxy = trimmed.includes('x.com') || trimmed.includes('twitter.com') || trimmed.includes('video.twimg.com') || trimmed.includes('tiktok.com');
  let fileData;
  if (needsProxy) {
    const res = await fetch(`/api/download?url=${encodeURIComponent(trimmed)}&raw=true`);
    if (!res.ok) throw new Error(`Błąd API (${res.status})`);
    fileData = new Uint8Array(await (await res.blob()).arrayBuffer());
  } else {
    fileData = await fetchFile(trimmed);
  }
  cachedUrl.value = trimmed; cachedFileData.value = new Uint8Array(fileData.slice().buffer);
  return new Uint8Array(fileData.slice().buffer);
}

// ---- VIDEO METADATA ----
async function getVideoMetadata(fileData, ext = 'mp4') {
  if (ext === 'webp') {
    const meta = parseWebPMetadata(fileData.buffer.slice(fileData.byteOffset, fileData.byteOffset+fileData.byteLength));
    return meta || { duration: null, width: null, height: null, fps: null };
  }
  // Zachowujemy oryginalne rozszerzenie w nazwie pliku tymczasowego —
  // ffmpeg rozpoznaje format z rozszerzenia, więc 'meta.gif' jest wymagane dla GIF-a.
  const tmpName = `meta.${ext}`;
  const dataCopy = new Uint8Array(fileData.slice().buffer);
  await ffmpeg.writeFile(tmpName, dataCopy);
  let fullLog = '';
  const logHandler = ({ message }) => { fullLog += message + '\n'; };
  ffmpeg.on('log', logHandler);
  try { await ffmpeg.exec(['-i', tmpName]); } catch(e) {}
  ffmpeg.off('log', logHandler);
  await ffmpeg.deleteFile(tmpName);
  let duration=null, w=null, h=null, fpsv=null;
  const durMatch = fullLog.match(/Duration: (\d{2}):(\d{2}):(\d{2}(?:\.\d+)?)/);
  if (durMatch) duration = parseInt(durMatch[1])*3600 + parseInt(durMatch[2])*60 + parseFloat(durMatch[3]);
  const sizeMatch = fullLog.match(/Stream #\d+:\d+.*?[Vv]ideo:.*? (\d{2,})x(\d{2,})/);
  if (sizeMatch) { w = parseInt(sizeMatch[1]); h = parseInt(sizeMatch[2]); }
  const fpsMatch = fullLog.match(/(\d+(?:\.\d+)?)\s*fps/);
  if (fpsMatch) fpsv = parseFloat(fpsMatch[1]);
  else { const tbrMatch = fullLog.match(/(\d+(?:\.\d+)?)\s*tbr/); if (tbrMatch) fpsv = parseFloat(tbrMatch[1]); }
  return { duration, width: w, height: h, fps: fpsv };
}

async function fetchAndSetDuration() {
  if (isBatchRunning.value) return;
  if (!videoUrl.value.trim()) return;
  resetConversionState();
  isFetching.value = true; error.value = '';
  try {
    const fileData = await loadLink(videoUrl.value);
    if (!fileData) { recordLink(videoUrl.value); return; } // same zdjęcia — nic do konwersji
    const url = videoUrl.value.trim().toLowerCase();
    inputExt.value = url.endsWith('.webp') ? 'webp' : url.endsWith('.gif') ? 'gif' : 'mp4';
    const metadata = await getVideoMetadata(fileData, inputExt.value);
    originalSize.value = fileData.length; originalWidth.value = metadata.width;
    originalHeight.value = metadata.height; originalDuration.value = metadata.duration;
    if (inputExt.value === 'webp') {
      const meta = parseWebPMetadata(fileData.buffer.slice(fileData.byteOffset, fileData.byteOffset+fileData.byteLength));
      originalFps.value = (meta && meta.duration >0) ? Math.round((meta.frameCount/meta.duration)*10)/10 : (meta ? meta.frameCount : null);
    } else { originalFps.value = metadata.fps; }
    if (metadata.duration) endTime.value = metadata.duration;
    if (useOriginalWidth.value && metadata.width) width.value = metadata.width;
  } catch(e) { error.value = `Błąd pobierania: ${e.message}`; }
  finally { isFetching.value = false; }
}

// ---- PREVIEW FRAME ----
async function loadPreviewFrame() {
  if (!videoUrl.value.trim() || !ffmpeg || isPhotoOnlyLink.value) return;
  isLoadingPreview.value = true; error.value = '';
  try {
    const fileData = await fetchVideo(videoUrl.value);
    if (inputExt.value === 'webp') {
      const meta = parseWebPMetadata(fileData.buffer.slice(fileData.byteOffset, fileData.byteOffset+fileData.byteLength));
      if (meta) { previewNaturalWidth.value = meta.width; previewNaturalHeight.value = meta.height; }
      const blob = new Blob([fileData], { type: 'image/webp' });
      clearPreview();
      previewFrame.value = URL.createObjectURL(blob);
      isLoadingPreview.value = false;
      return;
    }
    await ffmpeg.writeFile(`preview_in.${inputExt.value === 'gif' ? 'gif' : 'mp4'}`, new Uint8Array(fileData.slice().buffer));
    const previewInFile = `preview_in.${inputExt.value === 'gif' ? 'gif' : 'mp4'}`;
    const frameTime = startTime.value + (endTime.value - startTime.value) * 0.3;
    await ffmpeg.exec(['-i',previewInFile,'-ss',frameTime.toFixed(2),'-vframes','1','-c:v','png','-f','image2pipe','preview_frame.png']);
    const frameData = await ffmpeg.readFile('preview_frame.png');
    const blob = new Blob([frameData.buffer], { type: 'image/png' });
    clearPreview();
    previewFrame.value = URL.createObjectURL(blob);
    await ffmpeg.deleteFile(previewInFile);
    await ffmpeg.deleteFile('preview_frame.png');
  } catch(e) { error.value = `Błąd podglądu: ${e.message}`; console.error(e); }
  finally { isLoadingPreview.value = false; }
}

function onPreviewLoaded() {
  const img = previewImg.value;
  if (!img) return;
  previewNaturalWidth.value = img.naturalWidth;
  previewNaturalHeight.value = img.naturalHeight;
  nextTick(redrawPreviewOverlay);
}

// ---- ANALIZA ROZMIARU ----
async function analyzeAndEstimate(attempt = 0, preloadedFileData = null) {
  if (!videoUrl.value.trim() || inputExt.value === 'webp') {
    if (inputExt.value === 'webp') error.value = 'Analiza rozmiaru dla WebP nie jest obsługiwana.';
    return;
  }
  error.value = '';
  if (attempt === 0) { estimatedSize.value = null; sizeConfidence.value = null; trimmedThisRun = false; if (!isConverting.value) fpsCeiling = fps.value; }
  if (isConverting.value) conversionStage.value = `Dopasowywanie parametrów do limitu rozmiaru (próba ${attempt + 1}/8)...`;
  try {
    const fileData = preloadedFileData || await fetchVideo(videoUrl.value);
    const analyzeExt  = inputExt.value === 'gif' ? 'gif' : 'mp4';
    const analyzeFile = `analyze.${analyzeExt}`;
    await ffmpeg.writeFile(analyzeFile, new Uint8Array(fileData.slice().buffer));
    const duration = endTime.value - startTime.value;
    const fmt = outputFormat.value;
    const overhead = CONTAINER_OVERHEAD[fmt] || 1000;

    // Próbkujemy w KILKU miejscach rozłożonych po całym klipie (nie jeden ciągły fragment),
    // żeby uśrednić różnice w złożoności treści (np. spokojny początek vs. dynamiczna końcówka).
    // Krótsze klipy dostają mniej segmentów, żeby uniknąć nakładania się okien próbek.
    const SEGMENT_FRACTIONS = duration < 3 ? [0.5] : duration < 8 ? [0.25, 0.7] : [0.15, 0.5, 0.82];
    const perSegDuration = Math.max(0.3, Math.min(1.2, (Math.min(3.0, duration * 0.3)) / SEGMENT_FRACTIONS.length));

    let totalSampleBytes = 0;
    let totalSampledSeconds = 0;
    let totalSampledFrames = 0;

    let sharedGifPalette = null;
    if (fmt === 'gif') {
      const gifMaxColors = Math.max(2, Math.min(256, Math.round(quality.value * 2.56)));
      // KLUCZOWE dla dokładności: paleta generowana RAZ z CAŁEGO wybranego zakresu —
      // dokładnie tak jak zrobi to finalne kodowanie. Gdyby każdy segment próbki budował
      // WŁASNĄ paletę (dopasowaną tylko do wąskiego okna), kompresowałby się nienaturalnie
      // dobrze — pełny klip ma więcej zróżnicowania treści, więc ta sama liczba kolorów
      // musi się na nie "rozciągnąć", dając więcej ditheringu i gorszą kompresję niż
      // sugerowałaby próbka z lokalną paletą. To główne źródło zaniżonej prognozy dla GIF.
      await ffmpeg.exec(['-ss',startTime.value.toString(),'-to',endTime.value.toString(),'-i',analyzeFile,'-vf',buildVfFilter()+`,palettegen=max_colors=${gifMaxColors}`,'palette_full.png']);
      sharedGifPalette = 'palette_full.png';
    }

    for (const frac of SEGMENT_FRACTIONS) {
      const rawStart = startTime.value + duration * frac;
      const segStart = Math.max(startTime.value, Math.min(rawStart, endTime.value - perSegDuration));
      const segDuration = Math.min(perSegDuration, endTime.value - segStart);
      if (segDuration <= 0) continue;

      let sampleBytes;
      if (fmt === 'gif') {
        await ffmpeg.exec(['-ss',segStart.toFixed(2),'-t',segDuration.toFixed(2),'-i',analyzeFile,'-i',sharedGifPalette,'-filter_complex',`[0:v]${buildVfFilter()}[v];[v][1:v]paletteuse=dither=bayer`,'-loop','0','sample_seg.gif']);
        sampleBytes = (await ffmpeg.readFile('sample_seg.gif')).length;
        await ffmpeg.deleteFile('sample_seg.gif');
      } else if (fmt === 'webp') {
        await ffmpeg.exec(['-i',analyzeFile,'-ss',segStart.toFixed(2),'-t',segDuration.toFixed(2),'-vf',buildVfFilter(),'-c:v','webp','-q:v',quality.value.toString(),'-loop','0','-preset','default','-an','sample_seg.webp']);
        sampleBytes = (await ffmpeg.readFile('sample_seg.webp')).length;
        await ffmpeg.deleteFile('sample_seg.webp');
      } else {
        await ffmpeg.exec(['-i',analyzeFile,'-ss',segStart.toFixed(2),'-t',segDuration.toFixed(2),'-vf',buildVfFilter(),'-c:v','libx264','-pix_fmt','yuv420p','-crf',qualityToCrf().toString(),'-c:a','aac','-b:a','128k','-movflags','+faststart','sample_seg.mp4']);
        sampleBytes = (await ffmpeg.readFile('sample_seg.mp4')).length;
        await ffmpeg.deleteFile('sample_seg.mp4');
      }

      // Odejmujemy narzut kontenera KAŻDEGO segmentu z osobna (to N osobnych plików),
      // dodamy go z powrotem raz na końcu (finalny plik to jeden kontener).
      totalSampleBytes   += Math.max(0, sampleBytes - overhead);
      totalSampledSeconds += segDuration;
      totalSampledFrames  += Math.floor(segDuration * fps.value);
    }
    if (sharedGifPalette) await ffmpeg.deleteFile(sharedGifPalette);

    if (fmt === 'gif') {
      const totalFrames = Math.floor(duration * fps.value);
      if (totalSampledFrames > 0) {
        const rawEstimate = overhead + (totalSampleBytes / totalSampledFrames) * totalFrames;
        estimatedSize.value = Math.round(rawEstimate * sizeEstimationCorrection.value.gif);
        sizeConfidence.value = 0.9;
      } else { estimatedSize.value = totalSampleBytes + overhead; sizeConfidence.value = 0.5; }
    } else {
      const rawEstimate = overhead + (totalSampleBytes / totalSampledSeconds) * duration;
      estimatedSize.value = Math.round(rawEstimate * sizeEstimationCorrection.value[fmt]);
      sizeConfidence.value = fmt === 'webp' ? 0.92 : 0.88;
    }
    await ffmpeg.deleteFile(analyzeFile);

    if (limitSizeEnabled.value && attempt < 8) {
      const targetBytes = targetSizeMB.value * 1024 * 1024;
      const tooBig   = estimatedSize.value > targetBytes * SIZE_BAND_HI;
      const tooSmall = !trimmedThisRun && estimatedSize.value < targetBytes * SIZE_BAND_LO;
      if (tooBig || tooSmall) {
        let changed = adjustParamsToTarget(estimatedSize.value, targetBytes, tooSmall);
        // Parametry wyczerpane (minima FPS/szerokości + jakość) → skracamy czas.
        if (!changed && tooBig) changed = trimDurationToTarget(estimatedSize.value, targetBytes);
        // Przekazujemy dalej ten sam fileData, żeby rekurencja nie pobierała wideo ponownie z sieci.
        if (changed) await analyzeAndEstimate(attempt + 1, fileData);
      }
      // W przeciwnym razie estymata mieści się w paśmie [95%-100% celu] — wystarczająco blisko.
    }
  } catch(e) { error.value = `Błąd analizy: ${e.message}`; console.error(e); }
}

// ---- KONWERSJA ----
let outputFrameCount_actual = 0;

async function convertViaCanvas(fileData, srcExt) {
  const userStart  = startTime.value;
  const userEnd    = endTime.value;
  const userFps    = fps.value;
  const targetDuration = Math.max(0.1, userEnd - userStart);
  const outputFrameCount = Math.max(1, Math.floor(targetDuration * userFps));

  const cl = cropLeft.value||0, cr = cropRight.value||0, ct = cropTop.value||0, cb = cropBottom.value||0;
  const hasCrop = cropEnabled.value && (cl+cr+ct+cb > 0);
  const hasFlip = flipHorizontal.value || flipVertical.value || rotate90.value !== 0;
  const hasOverlays = overlays.value.some(item =>
    (item.type === 'text' && item.text.trim() !== '') ||
    (item.type === 'image' && !!item.imageSrc)
  );
  if (hasOverlays) await preloadOverlayImages();

  let srcW, srcH, srcFps, totalFrames;

  if (srcExt === 'webp') {
    const meta = parseWebPMetadata(fileData.buffer.slice(fileData.byteOffset, fileData.byteOffset+fileData.byteLength));
    if (!meta) throw new Error('Nie udało się odczytać metadanych WebP.');
    srcW = meta.width; srcH = meta.height;
    const totalDuration = meta.duration || 1;
    totalFrames = meta.frameCount;
    srcFps = totalFrames / totalDuration;
  } else {
    const meta = await getVideoMetadata(fileData, 'mp4');
    srcW = meta.width || width.value; srcH = meta.height || Math.round(width.value * 9 / 16);
    srcFps = meta.fps || 25;
    totalFrames = Math.round(meta.duration * srcFps);
  }

  const cropW = Math.max(1, srcW - cl - cr);
  const cropH = Math.max(1, srcH - ct - cb);
  let outW = width.value;
  let outH = Math.round(outW * cropH / cropW);
  outH = Math.max(2, outH % 2 === 0 ? outH : outH + 1);

  resultWidth.value = outW;
  resultHeight.value = outH;
  resultDuration.value = targetDuration;

  const canvas = document.createElement('canvas');
  canvas.width = outW; canvas.height = outH;
  const ctx = canvas.getContext('2d', { willReadFrequently: true });

  if (srcExt === 'webp') {
    if (typeof ImageDecoder === 'undefined') throw new Error('Edycja plików WebP wymaga przeglądarki z ImageDecoder (Chrome/Edge).');
    const decoder = new ImageDecoder({ data: fileData, type: 'image/webp' });
    await decoder.tracks.ready;
    const myFfmpegGen = ffmpegGeneration;

    for (let i = 0; i < outputFrameCount; i++) {
      // Ta pętla dekoduje klatki i rysuje na canvasie w czystym JS — FFmpeg nie
      // generuje tu żadnych zdarzeń log/progress, więc ręcznie odświeżamy "puls",
      // żeby watchdog (patrz raceWithHangWatchdog) nie uznał tego za zawieszenie.
      lastFfmpegActivityAt = Date.now();
      if (ffmpegGeneration !== myFfmpegGen) {
        throw new Error('Przerwano: silnik FFmpeg został zrestartowany w trakcie przetwarzania tego pliku.');
      }
      const t = userStart + (i / userFps);
      const srcIndex = Math.min(totalFrames-1, Math.max(0, Math.floor(t * srcFps)));
      const result = await decoder.decode({ frameIndex: srcIndex });
      const frame = result.image;
      ctx.clearRect(0, 0, outW, outH);

      ctx.save();
      if (hasFlip) {
        ctx.translate(outW/2, outH/2);
        if (rotate90.value === 90) ctx.rotate(Math.PI/2);
        else if (rotate90.value === 180) ctx.rotate(Math.PI);
        else if (rotate90.value === 270) ctx.rotate(-Math.PI/2);
        ctx.scale(flipHorizontal.value ? -1 : 1, flipVertical.value ? -1 : 1);
        ctx.translate(-outW/2, -outH/2);
      }
      if (hasCrop) {
        ctx.drawImage(frame, cl, ct, cropW, cropH, 0, 0, outW, outH);
      } else {
        ctx.drawImage(frame, 0, 0, outW, outH);
      }
      ctx.restore();

      if (hasOverlays) drawOverlaysOnCanvas(ctx, outW, outH);
      frame.close();
      const blob = await new Promise(resolve => canvas.toBlob(resolve, 'image/png'));
      const buf = await blob.arrayBuffer();
      await ffmpeg.writeFile(`frame_${String(i).padStart(5,'0')}.png`, new Uint8Array(buf));
    }
    decoder.close();
  } else {
    const convInExt  = srcExt === 'gif' ? 'gif' : 'mp4';
    const convInFile = `conv_input.${convInExt}`;
    await ffmpeg.writeFile(convInFile, new Uint8Array(fileData.slice().buffer));
    await ffmpeg.exec([
      '-i', convInFile,
      '-ss', userStart.toString(),
      '-to', userEnd.toString(),
      '-vf', (hasCrop ? `crop=${srcW-cl-cr}:${srcH-ct-cb}:${cl}:${ct},` : '') + `fps=${userFps}`,
      '-f', 'image2',
      'rawframe_%05d.png',
    ]);

    let frameIdx = 0;
    const myFfmpegGen = ffmpegGeneration;
    for (let i = 0; i < outputFrameCount; i++) {
      // Jak wyżej: dekodowanie PNG + rysowanie na canvasie to czysty JS, niewidoczny
      // dla watchdoga FFmpeg — odświeżamy puls ręcznie i przerywamy, jeśli w
      // międzyczasie silnik został zrestartowany (żeby nie pisać do nowej instancji).
      lastFfmpegActivityAt = Date.now();
      if (ffmpegGeneration !== myFfmpegGen) {
        throw new Error('Przerwano: silnik FFmpeg został zrestartowany w trakcie przetwarzania tego pliku.');
      }
      const fname = `rawframe_${String(i+1).padStart(5,'0')}.png`;
      let rawData;
      try { rawData = await ffmpeg.readFile(fname); } catch(e) {
        outputFrameCount_actual = i;
        break;
      }
      const imgBlob = new Blob([rawData.buffer], { type: 'image/png' });
      const imgBitmap = await createImageBitmap(imgBlob);
      ctx.clearRect(0, 0, outW, outH);

      ctx.save();
      if (hasFlip) {
        ctx.translate(outW/2, outH/2);
        if (rotate90.value === 90) ctx.rotate(Math.PI/2);
        else if (rotate90.value === 180) ctx.rotate(Math.PI);
        else if (rotate90.value === 270) ctx.rotate(-Math.PI/2);
        ctx.scale(flipHorizontal.value ? -1 : 1, flipVertical.value ? -1 : 1);
        ctx.translate(-outW/2, -outH/2);
      }
      ctx.drawImage(imgBitmap, 0, 0, outW, outH);
      ctx.restore();

      imgBitmap.close();
      if (hasOverlays) drawOverlaysOnCanvas(ctx, outW, outH);
      const outBlob = await new Promise(resolve => canvas.toBlob(resolve, 'image/png'));
      const outBuf = await outBlob.arrayBuffer();
      await ffmpeg.writeFile(`frame_${String(i).padStart(5,'0')}.png`, new Uint8Array(outBuf));
      await ffmpeg.deleteFile(fname);
      frameIdx = i + 1;
    }

    await ffmpeg.deleteFile(convInFile);
    outputFrameCount_actual = frameIdx;
  }

  const actualFrameCount = srcExt === 'webp' ? outputFrameCount : (outputFrameCount_actual ?? outputFrameCount);

  if (outputFormat.value === 'gif') {
    const gifMaxColors = Math.max(2, Math.min(256, Math.round(quality.value * 2.56)));
    await ffmpeg.exec([
      '-f','image2','-framerate',userFps.toString(),'-i','frame_%05d.png',
      '-vf',`split[s0][s1];[s0]palettegen=max_colors=${gifMaxColors}[p];[s1][p]paletteuse=dither=bayer`,
      '-loop','0','output.gif',
    ]);
  } else if (outputFormat.value === 'webp') {
    await ffmpeg.exec([
      '-f','image2','-framerate',userFps.toString(),'-i','frame_%05d.png',
      '-c:v','libwebp','-q:v',quality.value.toString(),'-loop','0','-preset','default','-an','output.webp',
    ]);
  } else {
    // MP4 z tej ścieżki (kadrowanie/nakładki/odbicie) powstaje wyłącznie z wyekstrahowanych
    // klatek PNG, więc — tak jak dotychczasowy GIF/WebP z tego pipeline'u — wynik jest BEZ DŹWIĘKU.
    await ffmpeg.exec([
      '-f','image2','-framerate',userFps.toString(),'-i','frame_%05d.png',
      '-c:v','libx264','-pix_fmt','yuv420p','-crf',qualityToCrf().toString(),
      '-movflags','+faststart','-an','output.mp4',
    ]);
  }

  for (let i = 0; i < actualFrameCount; i++) {
    try { await ffmpeg.deleteFile(`frame_${String(i).padStart(5,'0')}.png`); } catch(e) {}
  }

  const outExt = outputFormat.value;
  const data = await ffmpeg.readFile('output.' + outExt);
  resultBlob.value = new Blob([data.buffer], { type: mimeForFormat(outExt) });
  resultUrl.value = URL.createObjectURL(resultBlob.value);
  await ffmpeg.deleteFile('output.' + outExt);
}

async function performEncode(fileData) {
  const hasCrop = cropEnabled.value && (cropLeft.value+cropRight.value+cropTop.value+cropBottom.value > 0);
  const hasFlip = flipHorizontal.value || flipVertical.value || rotate90.value !== 0;
  const hasOverlays = overlays.value.some(item =>
    (item.type === 'text' && item.text.trim() !== '') ||
    (item.type === 'image' && !!item.imageSrc)
  );

  const cl = cropLeft.value||0, cr = cropRight.value||0, ct = cropTop.value||0, cb = cropBottom.value||0;
  const srcW = originalWidth.value || width.value;
  const srcH = originalHeight.value || Math.round(width.value * 9 / 16);
  const cropW = Math.max(1, srcW - cl - cr);
  const cropH = Math.max(1, srcH - ct - cb);
  resultWidth.value = width.value;
  resultHeight.value = Math.round(width.value * cropH / cropW);
  resultDuration.value = Math.max(0.1, endTime.value - startTime.value);

  if (inputExt.value === 'webp') {
    await convertViaCanvas(fileData, 'webp');
  } else if (hasCrop || hasOverlays || hasFlip) {
    await convertViaCanvas(fileData, inputExt.value === 'gif' ? 'gif' : 'mp4');
  } else {
    // GIF i MP4 — ffmpeg dekoduje oba natywnie; używamy właściwego rozszerzenia
    const inExt = inputExt.value === 'gif' ? 'gif' : 'mp4';
    const inFile = `input.${inExt}`;
    await ffmpeg.writeFile(inFile, new Uint8Array(fileData.slice().buffer));
    if (outputFormat.value === 'gif') {
      const gifMaxColors = Math.max(2, Math.min(256, Math.round(quality.value * 2.56)));
      await ffmpeg.exec(['-i',inFile,'-ss',startTime.value.toString(),'-to',endTime.value.toString(),'-vf',buildVfFilter()+`,split[s0][s1];[s0]palettegen=max_colors=${gifMaxColors}[p];[s1][p]paletteuse=dither=bayer`,'-loop','0','output.gif']);
    } else if (outputFormat.value === 'webp') {
      await ffmpeg.exec(['-i',inFile,'-ss',startTime.value.toString(),'-to',endTime.value.toString(),'-vf',buildVfFilter(),'-c:v','webp','-q:v',quality.value.toString(),'-loop','0','-preset','default','-an','output.webp']);
    } else {
      await ffmpeg.exec(['-i',inFile,'-ss',startTime.value.toString(),'-to',endTime.value.toString(),'-vf',buildVfFilter(),'-c:v','libx264','-pix_fmt','yuv420p','-crf',qualityToCrf().toString(),'-c:a','aac','-b:a','128k','-movflags','+faststart','output.mp4']);
    }
    const outExt = outputFormat.value;
    const data = await ffmpeg.readFile('output.' + outExt);
    resultBlob.value = new Blob([data.buffer], { type: mimeForFormat(outExt) });
    resultUrl.value = URL.createObjectURL(resultBlob.value);
    await ffmpeg.deleteFile(inFile);
    await ffmpeg.deleteFile('output.' + outExt);
  }
}

async function convert() {
  if (!videoUrl.value.trim()) { error.value = 'Wprowadź link do wideo lub wgraj plik.'; return; }
  error.value = ''; resultUrl.value = null; resultBlob.value = null; isConverting.value = true;
  trimmedThisRun = false;
  fpsCeiling = fps.value;
  let crashed = false;
  if (!isBatchRunning.value) recordLink(videoUrl.value);
  conversionStage.value = '';

  try {
    // "Konwertuj" bez wcześniejszego "Pobierz z linku" — najpierw sprawdzamy zawartość linku.
    if (cachedUrl.value !== videoUrl.value.trim() && /^https?:/i.test(videoUrl.value.trim())) {
      conversionStage.value = 'Sprawdzam zawartość linku...';
      if (!(await loadLink(videoUrl.value))) return; // same zdjęcia
    }
    const fileData = await fetchVideo(videoUrl.value);
    const targetBytes = targetSizeMB.value * 1024 * 1024;

    // KROK 1: jeśli włączony limit rozmiaru, próba "w tle" na krótkiej próbce —
    // dostosowuje Szerokość / FPS / Jakość (w OBIE strony — patrz analyzeAndEstimate),
    // zanim wygenerujemy pełny plik. (Dla wejścia WebP analiza próbki nie jest wspierana.)
    if (limitSizeEnabled.value && inputExt.value !== 'webp') {
      await analyzeAndEstimate(0, fileData);
    }

    // KROK 2: generujemy właściwy plik.
    conversionStage.value = 'Generowanie pliku...';
    await performEncode(fileData);

    // Uczenie współczynnika korekcji: porównujemy realny rozmiar z prognozą
    // i zapamiętujemy stosunek, żeby następne estymacje były celniejsze.
    if (estimatedSize.value && estimatedSize.value > 0 && resultBlob.value) {
      const correctionFromThisEncode = resultBlob.value.size / estimatedSize.value;
      // Wygładzone uśrednianie: 30% starej wartości + 70% nowego pomiaru
      const fmt = outputFormat.value;
      const oldCorrection = sizeEstimationCorrection.value[fmt];
      sizeEstimationCorrection.value = {
        ...sizeEstimationCorrection.value,
        [fmt]: 0.3 * oldCorrection + 0.7 * correctionFromThisEncode,
      };
    }

    // KROK 3: realna weryfikacja PO wygenerowaniu — próbka to tylko przybliżenie, więc
    // dociągamy jeszcze raz na podstawie PRAWDZIWEGO rozmiaru: jeśli plik jest za duży,
    // zmniejszamy parametry; jeśli jest wyraźnie MNIEJSZY niż limit, zwiększamy je, żeby
    // zbliżyć się do zadanego rozmiaru (a nie zostawiać niepotrzebny zapas) — ale zawsze
    // z marginesem bezpieczeństwa, żeby nigdy nie przekroczyć limitu.
    if (limitSizeEnabled.value) {
      const MAX_FINAL_ATTEMPTS = 6; // zapas na kroki jakości + skrócenie czasu
      let finalAttempt = 0;
      while (resultBlob.value && finalAttempt < MAX_FINAL_ATTEMPTS) {
        const size = resultBlob.value.size;
        const tooBig   = size > targetBytes;
        const tooSmall = !trimmedThisRun && size < targetBytes * SIZE_FINAL_LO;
        if (!tooBig && !tooSmall) break; // w paśmie 95–100% celu — gotowe

        finalAttempt++;
        let changed = adjustParamsToTarget(size, targetBytes, tooSmall);
        let trimmedNow = false;
        if (!changed && tooBig) {
          // FPS / szerokość / jakość wyczerpane → ostatnia dźwignia: skrócenie czasu.
          changed = trimDurationToTarget(size, targetBytes);
          trimmedNow = changed;
        }
        if (!changed) break; // parametry utknęły na granicy (min. lub maks.) — dalsze próby nic nie dadzą

        conversionStage.value = trimmedNow
          ? `Plik nadal za duży (${formatFileSize(size)}) przy minimalnych parametrach — skracam czas do ${(endTime.value - startTime.value).toFixed(1)} s (próba ${finalAttempt}/${MAX_FINAL_ATTEMPTS})...`
          : tooBig
          ? `Plik za duży (${formatFileSize(size)}) — zmniejszam parametry i generuję ponownie (próba ${finalAttempt}/${MAX_FINAL_ATTEMPTS})...`
          : `Plik mniejszy niż limit (${formatFileSize(size)}) — zwiększam parametry, by zbliżyć się do ${targetSizeMB.value} MB (próba ${finalAttempt}/${MAX_FINAL_ATTEMPTS})...`;
        await performEncode(fileData);
      }
    }
  } catch(e) {
    error.value = `Błąd konwersji: ${e?.message || String(e) || 'nieznany błąd'}`;
    console.error(e);
    if (isWasmCrashError(e)) {
      crashed = true;
      // W trybie wsadowym restart robi processBatchItem (i ponawia pozycję); tu tylko tryb pojedynczy.
      if (!isBatchRunning.value) {
        error.value += ' — silnik FFmpeg wyczerpał pamięć i został automatycznie zrestartowany. Spróbuj ponownie (ewentualnie z mniejszą szerokością / niższym FPS / krótszym zakresem).';
        try { await restartFfmpegEngine(); }
        catch (re) { console.error('Nie udało się zrestartować FFmpeg:', re); error.value = 'Nie udało się zrestartować silnika FFmpeg. Odśwież stronę.'; }
      }
    }
  }
  finally {
    // Pliki tymczasowe (klatki PNG, wejście, paleta) zostają w pamięci silnika, jeśli konwersja
    // przerwała się błędem — kumulują się i po kilku pozycjach wyczerpują pamięć. Sprzątamy zawsze.
    // Po awarii silnika pomijamy (instancja i tak zostanie zastąpiona nową).
    if (!crashed) await cleanupFfmpegFs();
    isConverting.value = false; conversionStage.value = '';
  }
}

const RANDOM_WORDS = [
  'aurora','bison','cobalt','delta','ember','falcon','granite','harbor',
  'indigo','jasper','kestrel','lagoon','mosaic','nebula','obsidian','prism',
  'quartz','raven','sierra','tundra','umber','vortex','willow','xenon','zephyr',
];

function buildDownloadName() {
  const url = videoUrl.value.trim();
  const ext = outputFormat.value;
  let base = '';

  if (url.startsWith('http://') || url.startsWith('https://')) {
    try {
      const pathname = new URL(url).pathname;
      const segment  = pathname.split('/').filter(Boolean).pop() || '';
      base = segment.replace(/\.[^.]+$/, '').replace(/[^a-zA-Z0-9_-]/g, '_').slice(0, 60);
    } catch (e) { base = ''; }
  } else if (url) {
    base = url.replace(/\.[^.]+$/, '').replace(/[^a-zA-Z0-9_-]/g, '_').slice(0, 60);
  }

  if (!base || base === '_' || base.replace(/_/g, '').length < 2) {
    const w1 = RANDOM_WORDS[Math.floor(Math.random() * RANDOM_WORDS.length)];
    const w2 = RANDOM_WORDS[Math.floor(Math.random() * RANDOM_WORDS.length)];
    base = `${w1}-${w2}-${Date.now().toString(36)}`;
  }

  return `temp_file${base}.${ext}`;
}

function downloadResult() {
  if (!resultBlob.value) return;
  const link = document.createElement('a');
  link.href = URL.createObjectURL(resultBlob.value);
  link.download = buildDownloadName();
  link.click();
  const photos = selectedPhotos.value;
  if (photos.length) setTimeout(() => saveFiles(photos), 400);
}

// =====================================================================
// ==========  PRZETWARZANIE WSADOWE (WIELE PLIKÓW / LINKÓW)  ==========
// =====================================================================
// Każda pozycja w kolejce jest ładowana i konwertowana PO KOLEI (sekwencyjnie),
// bo cała aplikacja opiera się na współdzielonym stanie (videoUrl, cachedFileData,
// resultBlob...) oraz jednej instancji ffmpeg.wasm. Ustawienia edycji (format,
// jakość, FPS, kadrowanie, nakładki tekstowe/graficzne) NIE są resetowane między
// pozycjami — celowo, żeby te same ustawienia dało się zastosować do wielu plików.

function genBatchId() {
  return Date.now().toString(36) + Math.random().toString(36).slice(2, 8);
}

function stripTcoLinks(text) {
  return (text || '').replace(/https?:\/\/t\.co\/\w+/g, '').trim();
}

// Wyciąga linki do mediów (wideo, opcjonalnie zdjęcia) z eksportu zakładek JSON.
// Obsługuje zarówno gołą tablicę wpisów, jak i obiekt z polem "bookmarks"/"data".
function extractBatchLinksFromBookmarks(json) {
  let entries;
  if (Array.isArray(json)) entries = json;
  else if (json && Array.isArray(json.bookmarks)) entries = json.bookmarks;
  else if (json && Array.isArray(json.data)) entries = json.data;
  else throw new Error('Nieznana struktura pliku JSON — oczekiwano tablicy wpisów z polem "media".');

  const seen = new Set(batchItems.value.filter(i => i.kind === 'url').map(i => i.source));
  const found = [];
  for (const entry of entries) {
    const media = Array.isArray(entry?.media) ? entry.media : [];
    for (const m of media) {
      const isVideo = m?.type === 'video' || m?.type === 'animated_gif';
      const isPhoto = m?.type === 'photo';
      if (!isVideo && !(isPhoto && batchIncludePhotos.value)) continue;
      const url = m.original || m.url;
      if (!url || seen.has(url)) continue;
      seen.add(url);
      const textLabel = stripTcoLinks(entry?.full_text).slice(0, 40);
      const label = textLabel || (entry?.screen_name ? `@${entry.screen_name}` : url);
      found.push({
        id: genBatchId(),
        kind: 'url',
        source: url,
        label: `${label} ${isPhoto ? '🖼️' : '🎬'}`,
        status: 'pending',
        errorMsg: '',
        resultBlob: null,
        resultName: '',
      });
    }
  }
  return found;
}

async function handleBookmarksJsonUpload(event) {
  const file = event.target.files[0];
  if (!file) return;
  error.value = '';
  try {
    const text = await file.text();
    const json = JSON.parse(text);
    const newItems = extractBatchLinksFromBookmarks(json);
    if (!newItems.length) {
      error.value = 'Nie znaleziono żadnych nowych linków wideo w tym pliku JSON.';
    } else {
      batchItems.value = [...batchItems.value, ...newItems];
      batchPanelOpen.value = true;
    }
  } catch (e) {
    error.value = `Błąd odczytu pliku JSON: ${e.message}`;
  } finally {
    event.target.value = '';
  }
}

function handleBatchFilesUpload(event) {
  const files = Array.from(event.target.files || []);
  if (!files.length) return;
  const existingKeys = new Set(
    batchItems.value.filter(i => i.kind === 'file').map(i => `${i.file.name}_${i.file.size}`)
  );
  const newItems = [];
  for (const file of files) {
    const key = `${file.name}_${file.size}`;
    if (existingKeys.has(key)) continue;
    existingKeys.add(key);
    newItems.push({
      id: genBatchId(),
      kind: 'file',
      file,
      source: file.name,
      label: file.name,
      status: 'pending',
      errorMsg: '',
      resultBlob: null,
      resultName: '',
    });
  }
  batchItems.value = [...batchItems.value, ...newItems];
  batchPanelOpen.value = true;
  event.target.value = '';
}

function removeBatchItem(id) {
  // Można usuwać pozycje także w trakcie przetwarzania — poza tą, która jest właśnie konwertowana.
  const target = batchItems.value.find(i => i.id === id);
  if (!target || target.status === 'processing') return;
  batchItems.value = batchItems.value.filter(i => i.id !== id);
}

// ===== HISTORIA LINKÓW =====
const LINK_HISTORY_MAX = 20;
function loadLinkHistory() {
  try {
    const arr = JSON.parse(localStorage.getItem('linkHistory') || '[]');
    return Array.isArray(arr) ? arr.filter(e => e && typeof e.url === 'string').slice(0, LINK_HISTORY_MAX) : [];
  } catch (e) { return []; }
}
const linkHistory = ref(loadLinkHistory());
const historyOpen = ref(false);
const historyCopiedKey = ref('');
let historyCopiedTimer = null;

function persistLinkHistory() {
  try { localStorage.setItem('linkHistory', JSON.stringify(linkHistory.value)); } catch (e) {}
}
// Zapisuje link na początku listy (duplikat jest przesuwany na górę), max LINK_HISTORY_MAX.
function recordLink(url) {
  const u = (url || '').trim();
  if (!/^https?:\/\/\S+$/i.test(u)) return; // tylko linki, nie nazwy plików
  linkHistory.value = [{ url: u, ts: Date.now() }, ...linkHistory.value.filter(e => e.url !== u)].slice(0, LINK_HISTORY_MAX);
  persistLinkHistory();
}
function clearLinkHistory() {
  if (!linkHistory.value.length) return;
  if (!window.confirm('Wyczyścić całą historię linków?')) return;
  linkHistory.value = [];
  persistLinkHistory();
}
async function copyTextToClipboard(text) {
  try {
    await navigator.clipboard.writeText(text);
    return true;
  } catch (e) {
    try { // fallback dla http / starszych przeglądarek mobilnych
      const ta = document.createElement('textarea');
      ta.value = text; ta.style.position = 'fixed'; ta.style.opacity = '0';
      document.body.appendChild(ta); ta.select();
      const ok = document.execCommand('copy');
      document.body.removeChild(ta);
      return ok;
    } catch (e2) { return false; }
  }
}
async function flashCopied(key, text) {
  if (!(await copyTextToClipboard(text))) { window.prompt('Skopiuj ręcznie:', text); return; }
  historyCopiedKey.value = key;
  clearTimeout(historyCopiedTimer);
  historyCopiedTimer = setTimeout(() => { historyCopiedKey.value = ''; }, 1800);
}
const copyHistoryLink = (url) => flashCopied(url, url);
const copyAllHistory = () => flashCopied('all', linkHistory.value.map(e => e.url).join('\n'));
function useHistoryLink(url) { if (!isConverting.value && !isBatchRunning.value) videoUrl.value = url; }
function queueHistoryLink(url) { batchLinkInput.value = url; addBatchLink(); batchPanelOpen.value = true; }

// Dodaje wklejony link (lub kilka, oddzielonych spacjami/enterami) do kolejki.
// Działa też w trakcie przetwarzania — runBatch na bieżąco podejmuje nowe pozycje.
const batchLinkInput = ref('');
const batchAddMessage = ref('');
let batchAddMessageTimer = null;

function setBatchAddMessage(msg) {
  batchAddMessage.value = msg;
  clearTimeout(batchAddMessageTimer);
  if (msg) batchAddMessageTimer = setTimeout(() => { batchAddMessage.value = ''; }, 4000);
}

function addBatchLink() {
  const parts = batchLinkInput.value.split(/\s+/).map(s => s.trim()).filter(Boolean);
  if (!parts.length) return;
  const seen = new Set(batchItems.value.filter(i => i.kind === 'url').map(i => i.source));
  const added = [];
  let invalid = 0, duplicates = 0;
  for (const link of parts) {
    if (!/^https?:\/\/\S+$/i.test(link)) { invalid++; continue; }
    if (seen.has(link)) { duplicates++; continue; }
    seen.add(link);
    added.push({
      id: genBatchId(),
      kind: 'url',
      source: link,
      label: link.replace(/^https?:\/\//i, '').slice(0, 60),
      status: 'pending',
      errorMsg: '',
      resultBlob: null,
      resultName: '',
    });
  }
  if (added.length) {
    batchItems.value = [...batchItems.value, ...added];
    added.forEach(a => recordLink(a.source));
    batchLinkInput.value = '';
  }
  const notes = [];
  if (added.length) notes.push(`Dodano do kolejki: ${added.length}`);
  if (duplicates) notes.push(`pominięto duplikaty: ${duplicates}`);
  if (invalid) notes.push(`nieprawidłowe linki (muszą zaczynać się od http/https): ${invalid}`);
  setBatchAddMessage(notes.join(' · '));
}

function clearBatchQueue() {
  if (isBatchRunning.value) return;
  batchItems.value = [];
}

// Ustala zakres startTime/endTime dla bieżącej pozycji z kolejki.
function applyBatchTimeRange(duration) {
  if (batchUseFullDuration.value) {
    startTime.value = 0;
    endTime.value = duration && duration > 0 ? duration : Math.max(endTime.value, 0.5);
  } else if (duration && duration > 0) {
    // Zachowaj ręcznie ustawiony zakres, ale przytnij go do długości TEGO pliku.
    endTime.value = Math.min(endTime.value, duration);
    startTime.value = Math.min(startTime.value, Math.max(0, endTime.value - 0.1));
  }
}

// Ładuje metadane pozycji typu "link" do współdzielonego stanu (jak fetchAndSetDuration,
// ale bez resetConversionState — ustawienia edycji mają przetrwać między pozycjami).
async function loadBatchUrlItem(item) {
  videoUrl.value = item.source;
  cachedFileData.value = null;
  cachedUrl.value = '';
  const fileData = await loadLink(item.source);
  item.files = linkMedia.value?.url === item.source.trim() ? linkMedia.value.photos : [];
  // Pozostałe filmy z tego samego posta trafiają do kolejki zaraz za tą pozycją.
  const extra = (linkMedia.value?.url === item.source.trim() ? linkMedia.value.videos.slice(1) : [])
    .filter(u => !batchItems.value.some(i => i.source === u))
    .map((u, n) => newUrlItem(u, `${item.label} (film ${n + 2})`));
  if (extra.length) batchItems.value.splice(batchItems.value.findIndex(i => i.id === item.id) + 1, 0, ...extra);
  if (!fileData) return false; // same zdjęcia — bez konwersji
  const lower = item.source.trim().toLowerCase();
  inputExt.value = lower.includes('.webp') ? 'webp' : lower.includes('.gif') ? 'gif' : 'mp4';
  const metadata = await getVideoMetadata(fileData, inputExt.value);
  originalSize.value = fileData.length;
  originalWidth.value = metadata.width;
  originalHeight.value = metadata.height;
  originalDuration.value = metadata.duration;
  if (inputExt.value === 'webp') {
    const meta = parseWebPMetadata(fileData.buffer.slice(fileData.byteOffset, fileData.byteOffset + fileData.byteLength));
    originalFps.value = (meta && meta.duration > 0) ? Math.round((meta.frameCount / meta.duration) * 10) / 10 : (meta ? meta.frameCount : null);
  } else {
    originalFps.value = metadata.fps;
  }
  applyBatchTimeRange(metadata.duration);
  if (useOriginalWidth.value && metadata.width) width.value = metadata.width;
  return true;
}

// Ładuje metadane pozycji typu "plik lokalny" (jak handleFileUpload, bez resetConversionState).
async function loadBatchFileItem(item) {
  const file = item.file;
  videoUrl.value = file.name;
  const arrayBuffer = await file.arrayBuffer();
  const fileData = new Uint8Array(arrayBuffer);
  cachedFileData.value = fileData;
  cachedUrl.value = file.name;
  const isWebP = file.name.toLowerCase().endsWith('.webp') || file.type === 'image/webp';
  const isGIF  = file.name.toLowerCase().endsWith('.gif')  || file.type === 'image/gif';
  inputExt.value = isWebP ? 'webp' : isGIF ? 'gif' : 'mp4';
  let metadata;
  if (isWebP) {
    metadata = parseWebPMetadata(fileData.buffer.slice(fileData.byteOffset, fileData.byteOffset + fileData.byteLength));
    if (!metadata) throw new Error('Nie udało się odczytać metadanych WebP.');
  } else {
    metadata = await getVideoMetadata(fileData, inputExt.value);
  }
  originalSize.value = file.size;
  originalWidth.value = metadata.width;
  originalHeight.value = metadata.height;
  originalDuration.value = metadata.duration;
  originalFps.value = isWebP
    ? (metadata.duration > 0 ? Math.round((metadata.frameCount / metadata.duration) * 10) / 10 : metadata.frameCount)
    : metadata.fps;
  applyBatchTimeRange(metadata.duration);
  if (useOriginalWidth.value && metadata.width) width.value = metadata.width;
}

// FFmpeg.wasm potrafi się "zawiesić" (wyciek pamięci w silniku WASM) po dłuższej
// serii konwersji w jednej instancji — wtedy pojedyncze wywołanie ffmpeg.exec()
// nigdy się nie kończy (ani sukcesem, ani błędem) i cała kolejka utyka w miejscu.
//
// Zwykły, sztywny limit czasu (np. "4 minuty na plik") źle się tu sprawdza:
// część plików (większe/dłuższe wideo, GIF w wysokiej rozdzielczości) POTRAFI
// legalnie potrzebować kilku minut i był fałszywie zabijany, mimo że silnik
// cały czas pracował. Dlatego zamiast tego pilnujemy AKTYWNOŚCI silnika
// (zdarzenia 'log'/'progress' z FFmpeg, patrz initFFmpeg): jeśli silnik przez
// dłuższy czas nie daje żadnego znaku życia — to jest zawieszenie. Jeśli
// pracuje, nawet długo, zostawiamy go w spokoju (do bezwzględnego górnego limitu).
const BATCH_IDLE_TIMEOUT_MS = 45000;        // brak JAKIEJKOLWIEK aktywności FFmpeg przez 45s = uznajemy silnik za zawieszony
const BATCH_HARD_CAP_MS     = 900000;       // absolutny sufit na 1 plik (15 min), nawet jeśli silnik cały czas "żyje"
const BATCH_RESTART_ENGINE_EVERY = 10;      // dodatkowo: prewencyjny restart silnika co N plików (higiena pamięci)

// Ściga realną pracę (ffmpeg) z "psem stróżującym", który patrzy na czas od
// ostatniego sygnału życia z silnika, a nie na sztywny, globalny stoper.
function raceWithHangWatchdog(promise, { idleLimitMs, hardCapMs }) {
  return new Promise((resolve, reject) => {
    const start = Date.now();
    let settled = false;
    const iv = setInterval(() => {
      if (settled) return;
      const idleFor = Date.now() - lastFfmpegActivityAt;
      const totalFor = Date.now() - start;
      if (idleFor > idleLimitMs) {
        settled = true;
        clearInterval(iv);
        reject(new Error(`Silnik FFmpeg nie wykazywał żadnej aktywności przez ${Math.round(idleLimitMs / 1000)}s — prawdopodobnie się zawiesił.`));
      } else if (totalFor > hardCapMs) {
        settled = true;
        clearInterval(iv);
        reject(new Error(`Przekroczono bezwzględny limit czasu na ten plik (${Math.round(hardCapMs / 60000)} min), mimo że silnik odpowiadał.`));
      }
    }, 2000);
    promise.then(
      (val) => { if (!settled) { settled = true; clearInterval(iv); resolve(val); } },
      (err) => { if (!settled) { settled = true; clearInterval(iv); reject(err); } }
    );
  });
}

// Awarie samego silnika WASM (nie błędy użytkownika): po takim błędzie instancja jest
// uszkodzona i KAŻDE kolejne ffmpeg.exec() też się wywala, dopóki jej nie zrestartujemy.
function isWasmCrashError(e) {
  const msg = (e?.message || String(e || ''));
  return /memory access out of bounds|out of memory|Aborted\(|RuntimeError|unreachable|ffmpeg\.terminate|called FFmpeg\.terminate/i.test(msg);
}

// Usuwa z wirtualnego systemu plików FFmpeg pliki tymczasowe tej aplikacji.
const FFMPEG_TMP_PATTERN = /^(frame_|rawframe_|conv_input\.|input\.|analyze\.|palette_full|sample_seg|output\.|preview_|meta\.)/;
async function cleanupFfmpegFs() {
  if (!ffmpeg) return;
  try {
    const entries = await ffmpeg.listDir('/');
    for (const ent of entries) {
      if (ent.isDir || !FFMPEG_TMP_PATTERN.test(ent.name)) continue;
      try { await ffmpeg.deleteFile(ent.name); } catch (e) { /* plik mógł już zniknąć */ }
    }
  } catch (e) {
    console.warn('Nie udało się posprzątać plików tymczasowych FFmpeg:', e);
  }
}

// Ubija bieżącą instancję FFmpeg i ładuje świeżą. Używane zarówno po wykryciu
// zawieszenia silnika, jak i prewencyjnie co kilka plików w długiej serii.
async function restartFfmpegEngine() {
  const old = ffmpeg;
  ffmpeg = null;
  ffmpegGeneration++;
  try { old?.terminate?.(); } catch (e) { console.warn('Nie udało się zatrzymać starej instancji FFmpeg:', e); }
  ffmpeg = await initFFmpeg();
  lastFfmpegActivityAt = Date.now();
}

// Ustawienia konwersji (FPS / Szerokość / Jakość) wybrane przez użytkownika przed startem serii.
// Dopasowanie do limitu rozmiaru zmienia te pola "w locie", więc bez przywracania zmiany z jednego
// pliku przechodziłyby na następne. Każda pozycja startuje z TYCH SAMYCH wartości, co zwykła konwersja.
let batchBaseParams = null;
function snapshotBatchParams() {
  batchBaseParams = { fps: fps.value, width: width.value, quality: quality.value };
}
function restoreBatchParams() {
  if (!batchBaseParams) return;
  fps.value = batchBaseParams.fps;
  width.value = batchBaseParams.width;
  quality.value = batchBaseParams.quality;
}

async function processBatchItem(item) {
  item.status = 'processing';
  item.errorMsg = '';
  if (resultUrl.value) URL.revokeObjectURL(resultUrl.value);
  resultUrl.value = null;
  resultBlob.value = null;
  estimatedSize.value = null;
  sizeConfidence.value = null;
  error.value = '';
  const startedAt = Date.now();
  lastFfmpegActivityAt = Date.now();
  let engineMayBeDead = false;
  // Skrócenie czasu przez limit rozmiaru dotyczy tylko tego pliku — nie przenosimy go na kolejne pozycje.
  restoreBatchParams(); // każdy plik startuje z ustawień użytkownika, nie z wyniku poprzedniego
  const savedStart = startTime.value, savedEnd = endTime.value;
  try {
    let needsConversion = true;
    const work = (async () => {
      if (item.kind === 'url') needsConversion = await loadBatchUrlItem(item);
      else await loadBatchFileItem(item);
      if (needsConversion) await convert();
    })();
    await raceWithHangWatchdog(work, { idleLimitMs: BATCH_IDLE_TIMEOUT_MS, hardCapMs: BATCH_HARD_CAP_MS });
    if (needsConversion) {
      if (!resultBlob.value) throw new Error(error.value || 'Nie udało się wygenerować pliku wynikowego.');
      item.resultBlob = resultBlob.value;
      item.resultName = buildDownloadName();
    }
    item.status = 'done';
  } catch (e) {
    item.status = 'error';
    item.errorMsg = e?.message || String(e);
    const hung = /aktywności|bezwzględny limit/i.test(item.errorMsg);
    const crashed = isWasmCrashError(e) || isWasmCrashError(item.errorMsg);
    engineMayBeDead = hung || crashed;
    // Awaria pamięci często wynika z kumulacji po poprzednich plikach — na świeżym silniku
    // ta sama pozycja zwykle przechodzi, więc dajemy jej JEDNĄ dodatkową szansę.
    if (crashed && !item.retriedAfterCrash) {
      item.retriedAfterCrash = true;
      item.status = 'pending';
    }
  }
  item.durationMs = Date.now() - startedAt;
  if (!batchUseFullDuration.value) { startTime.value = savedStart; endTime.value = savedEnd; }
  if (engineMayBeDead) {
    batchStatusMessage.value = 'Silnik FFmpeg przestał działać (awaria pamięci / brak odpowiedzi) — restartuję i kontynuuję kolejkę...';
    try { await restartFfmpegEngine(); }
    catch (e) { console.error('Nie udało się zrestartować FFmpeg po zawieszeniu:', e); error.value = 'Nie udało się zrestartować silnika FFmpeg. Odśwież stronę.'; }
    finally { batchStatusMessage.value = ''; }
  }
}

async function runBatch() {
  if (isBatchRunning.value) return;
  const nextItem = (handled) => batchItems.value.find(i => i.status !== 'done' && !handled.has(i.id));
  const handled = new Set();
  if (!nextItem(handled)) return;
  isBatchRunning.value = true;
  batchStopRequested.value = false;
  snapshotBatchParams();
  let sinceRestart = 0;
  // Kolejka jest czytana na bieżąco (nie jako migawka), więc linki dodane w trakcie
  // przetwarzania trafiają do tej samej serii. Każda pozycja jest brana najwyżej raz na uruchomienie.
  let item;
  while (!batchStopRequested.value && (item = nextItem(handled))) {
    handled.add(item.id);
    await processBatchItem(item);
    if (item.status === 'pending') handled.delete(item.id); // ponowienie po awarii silnika
    sinceRestart++;
    if (!batchStopRequested.value && sinceRestart >= BATCH_RESTART_ENGINE_EVERY) {
      sinceRestart = 0;
      batchStatusMessage.value = 'Prewencyjny restart silnika FFmpeg (zapobiega awariom przy długich seriach)...';
      try { await restartFfmpegEngine(); }
      catch (e) { console.error('Nie udało się zrestartować FFmpeg:', e); }
      finally { batchStatusMessage.value = ''; }
    }
  }
  restoreBatchParams(); // po serii pola wracają do wartości użytkownika
  batchBaseParams = null;
  isBatchRunning.value = false;
}

function stopBatch() {
  batchStopRequested.value = true;
}

// Ponawia WYŁĄCZNIE pozycje zakończone błędem (np. fałszywe zawieszenie, chwilowy
// błąd sieci) — gotowe pliki zostają nietknięte, nie trzeba przechodzić całej kolejki od nowa.
function retryFailedBatchItems() {
  if (isBatchRunning.value) return;
  for (const item of batchItems.value) {
    if (item.status === 'error') {
      item.status = 'pending';
      item.errorMsg = '';
    }
  }
  runBatch();
}

// Wszystkie pliki pozycji: przekonwertowane wideo i/lub zdjęcia w oryginale.
function batchItemFiles(item) {
  const converted = item.resultBlob ? [{ blob: item.resultBlob, name: item.resultName || `output.${outputFormat.value}` }] : [];
  return [...converted, ...(item.files || []).filter(p => p.selected)];
}

function downloadBatchItem(item) {
  saveFiles(batchItemFiles(item));
}

// Nadaje unikalne nazwy plikom trafiającym do archiwum ZIP (unika nadpisywania,
// gdy kilka pozycji wygenerowałoby tę samą nazwę wynikową).
function uniqueZipName(name, usedNames) {
  if (!usedNames.has(name)) { usedNames.add(name); return name; }
  const dot = name.lastIndexOf('.');
  const base = dot === -1 ? name : name.slice(0, dot);
  const ext = dot === -1 ? '' : name.slice(dot);
  let n = 2, candidate;
  do { candidate = `${base}_${n}${ext}`; n++; } while (usedNames.has(candidate));
  usedNames.add(candidate);
  return candidate;
}

async function downloadBatchAsZip(done) {
  const zip = new JSZip();
  const usedNames = new Set();
  for (const file of done.flatMap(batchItemFiles)) {
    zip.file(uniqueZipName(file.name, usedNames), file.blob);
  }
  const zipBlob = await zip.generateAsync({ type: 'blob' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(zipBlob);
  link.download = `konwersje_wsadowe_${Date.now().toString(36)}.zip`;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  setTimeout(() => URL.revokeObjectURL(link.href), 10000);
}

async function downloadBatchIndividually(done) {
  await saveFiles(done.flatMap(batchItemFiles));
}

// Pobiera wszystkie gotowe pliki na raz — jako jeden ZIP (domyślnie, jedno pobranie,
// bez ryzyka blokady przez przeglądarkę) albo jako osobne pliki. Zabezpieczone przed
// wielokrotnym/równoległym uruchomieniem tej samej operacji (to powodowało wcześniej
// "zapętlone" pobieranie przy powtórnych kliknięciach).
async function downloadAllBatchResults() {
  if (isDownloadingBatch.value) return;
  const done = batchItems.value.filter(i => i.status === 'done' && batchItemFiles(i).length);
  if (!done.length) return;
  isDownloadingBatch.value = true;
  try {
    if (batchDownloadAsZip.value) await downloadBatchAsZip(done);
    else await downloadBatchIndividually(done);
  } catch (e) {
    error.value = `Błąd pobierania: ${e.message}`;
  } finally {
    isDownloadingBatch.value = false;
  }
}

// ---- WATCHERY ----
watch(videoUrl, (newUrl) => {
  if (newUrl.trim() !== cachedUrl.value) {
    cachedFileData.value = null; cachedUrl.value = ''; estimatedSize.value = null;
    sizeConfidence.value = null; sizeEstimationCorrection.value = { gif: 1.0, webp: 1.0, mp4: 1.0 }; inputExt.value = 'mp4';
    originalSize.value = null; originalWidth.value = null; originalHeight.value = null;
    originalFps.value = null; originalDuration.value = null;
    resultWidth.value = 0; resultHeight.value = 0; resultDuration.value = 0;
    clearPreview();
  }
});

watch(cropTop,    (val) => { if (syncVertical.value && !suppressCropSync)   cropBottom.value = val; nextTick(redrawPreviewOverlay); }, { flush: 'sync' });
watch(cropBottom, (val) => { if (syncVertical.value && !suppressCropSync)   cropTop.value    = val; nextTick(redrawPreviewOverlay); }, { flush: 'sync' });
watch(cropLeft,   (val) => { if (syncHorizontal.value && !suppressCropSync) cropRight.value  = val; nextTick(redrawPreviewOverlay); }, { flush: 'sync' });
watch(cropRight,  (val) => { if (syncHorizontal.value && !suppressCropSync) cropLeft.value   = val; nextTick(redrawPreviewOverlay); }, { flush: 'sync' });

watch(activeOverlayIdx, () => nextTick(redrawPreviewOverlay));

watch(useOriginalWidth, async (enabled) => {
  if (enabled && cachedFileData.value && cachedUrl.value === videoUrl.value.trim()) {
    try {
      const copy = new Uint8Array(cachedFileData.value.slice().buffer);
      const metadata = await getVideoMetadata(copy, inputExt.value);
      if (metadata.width) width.value = metadata.width;
    } catch(e) { console.warn('Nie udało się odczytać szerokości:', e); }
  }
});
</script>

<style scoped>
/* ===== ROOT CONTAINER / THEME TOGGLE ===== */
.container {
  position: relative;
}

.theme-toggle-btn {
  position: absolute;
  top: 0.6rem;
  right: 0.6rem;
  height: 2.3rem;
  border-radius: 1.15rem;
  border: none;
  background-color: #eef1f5;
  font-size: 0.85rem;
  font-weight: 600;
  color: #444;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.35rem;
  padding: 0 0.9rem;
  transition: background-color 0.2s, transform 0.15s;
  touch-action: manipulation;
  z-index: 5;
}
.theme-toggle-btn:hover { background-color: #dde3ea; transform: scale(1.04); }
.theme-toggle-btn:active { transform: scale(0.96); }
.theme-icon { font-size: 1.15rem; line-height: 1; }
.theme-label { white-space: nowrap; }


/* ===== HISTORIA LINKÓW ===== */
.history-section { margin-bottom: 0.8rem; }
.history-panel { margin-top: 0.5rem; padding: 0.6rem; border: 1px solid #ddd; border-radius: 8px; }
.history-actions { display: flex; gap: 0.5rem; flex-wrap: wrap; margin-bottom: 0.5rem; }
.history-list { display: flex; flex-direction: column; gap: 0.3rem; max-height: 260px; overflow-y: auto; }
.history-item { display: flex; align-items: center; gap: 0.4rem; min-width: 0; }
.history-url { flex: 1 1 0; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-size: 0.8rem; }
.history-btns { display: flex; gap: 0.25rem; flex: 0 0 auto; }
.history-mini { width: 2rem; height: 2rem; padding: 0; flex: 0 0 auto; font-size: 0.85rem; cursor: pointer; border: 1px solid #ddd; border-radius: 6px; background: #f5f5f5; }
.history-mini:disabled { opacity: 0.5; cursor: not-allowed; }
.dark-mode .history-panel { border-color: #3a3d44; }
.dark-mode .history-mini { background: #2a2d34; border-color: #3a3d44; color: #e8e8e8; }

/* ===== MINIMA FPS / SZEROKOŚCI ===== */
.min-limit-input {
  width: 3.6rem;
  padding: 0.15rem 0.3rem;
  font-size: 0.78rem;
  text-align: center;
  border: 1px solid #ddd;
  border-radius: 6px;
  box-sizing: border-box;
}
.min-limit-input::placeholder { color: #aaa; }
.dark-mode .min-limit-input { background-color: #2a2d34; border: 1px solid #3a3d44; color: #e8e8e8; }

/* ===== PRZETWARZANIE WSADOWE ===== */
.batch-section {
  margin-top: 1rem;
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
}

.batch-panel {
  margin-top: 0.75rem;
  padding: 0.9rem;
  background: #f9f9f9;
  border: 1px solid #e0e0e0;
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  overflow-wrap: anywhere;
}

.batch-hint {
  margin: 0;
  font-size: 0.82rem;
  color: #666;
  line-height: 1.4;
  overflow-wrap: anywhere;
}

.batch-add-row {
  display: flex;
  flex-wrap: nowrap;
  gap: 0.5rem;
  align-items: stretch;
  width: 100%;
  box-sizing: border-box;
}
.batch-add-row .batch-link-input {
  flex: 1 1 0;
  width: auto;
  min-width: 0;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 0.9rem;
  box-sizing: border-box;
}
.batch-add-row .batch-add-btn {
  flex: 0 0 auto;
  width: auto;
  min-width: 0;
  padding: 0.5rem 0.9rem;
  white-space: nowrap;
}

.batch-upload-row,
.batch-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  align-items: center;
  max-width: 100%;
}

.batch-upload-row button,
.batch-actions button {
  white-space: normal;
  max-width: 100%;
  box-sizing: border-box;
}

.batch-options-row {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  max-width: 100%;
}

.checkbox-label {
  display: flex;
  align-items: flex-start;
  gap: 0.5rem;
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  font-size: 0.85rem;
  line-height: 1.4;
  cursor: pointer;
  word-break: break-word;
  overflow-wrap: anywhere;
}
.checkbox-label input[type="checkbox"] {
  flex: 0 0 auto;
  margin-top: 0.15rem;
}

.batch-status-message {
  margin: 0;
  padding: 0.5rem 0.75rem;
  background: #fff8e1;
  border: 1px solid #ffe082;
  border-radius: 8px;
  font-size: 0.82rem;
  color: #8a6d00;
  box-sizing: border-box;
  max-width: 100%;
  overflow-wrap: anywhere;
}

.batch-queue {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background: #fff;
  overflow: hidden;
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
}

.batch-queue-header {
  padding: 0.5rem 0.75rem;
  font-size: 0.82rem;
  font-weight: 600;
  color: #213547;
  background: #f0f0f0;
  border-bottom: 1px solid #e0e0e0;
  overflow-wrap: anywhere;
}

.batch-list {
  max-height: 260px;
  overflow-y: auto;
}

.batch-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.45rem 0.75rem;
  border-bottom: 1px solid #eee;
  font-size: 0.85rem;
  box-sizing: border-box;
  max-width: 100%;
  flex-wrap: wrap;
}
.batch-item:last-child { border-bottom: none; }

.batch-item-status { flex: 0 0 auto; }

.batch-item-label {
  flex: 1 1 auto;
  min-width: 0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  color: #333;
}

.batch-item-duration {
  flex: 0 0 auto;
  font-size: 0.72rem;
  color: #999;
  font-variant-numeric: tabular-nums;
}

.batch-item-error {
  flex: 0 1 auto;
  font-size: 0.75rem;
  color: #c0392b;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 40%;
}

.batch-item-dl,
.batch-item-remove {
  flex: 0 0 auto;
  border: 1px solid #e0e0e0;
  background: #fff;
  border-radius: 6px;
  width: 1.8rem;
  height: 1.8rem;
  line-height: 1;
  cursor: pointer;
  font-size: 0.85rem;
}
.batch-item-dl:hover { border-color: #1da1f2; color: #1da1f2; }
.batch-item-remove:hover:not(:disabled) { border-color: #e74c3c; color: #e74c3c; }
.batch-item-remove:disabled { opacity: 0.5; cursor: not-allowed; }

.batch-status-error .batch-item-label { color: #c0392b; }

/* ===== EDIT PANEL WRAPPER ===== */
.edit-panel {
  margin-top: 0.75rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.clickable-section-label {
  cursor: pointer;
  user-select: none;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.toggle-arrow {
  font-size: 0.8rem;
  color: #888;
}

.section-label {
  font-weight: 700;
  font-size: 0.9rem;
  color: #213547;
  margin-bottom: 0.5rem;
  padding-bottom: 0.3rem;
  border-bottom: 2px solid #e0e0e0;
}

/* ===== CROP CONTROLS ===== */
.crop-controls {
  margin-top: 0;
  padding: 0.75rem;
  background: #f9f9f9;
  border-radius: 10px;
  border: 1px solid #e0e0e0;
}

.crop-row-btns {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
  margin-top: 0.5rem;
}

.crop-drag-hint {
  margin: 0.5rem 0 0;
  font-size: 0.78rem;
  color: #888;
  font-style: italic;
}

.wide-btn {
  min-width: 2.8rem;
  padding: 0 0.8rem;
}

/* ===== TRANSFORM CONTROLS ===== */
.transform-controls {
  padding: 0.75rem;
  background: #f9f9f9;
  border-radius: 10px;
  border: 1px solid #e0e0e0;
}

.transform-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.5rem;
}

.transform-btn {
  padding: 0.55rem 0.75rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: white;
  color: #444;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s;
  touch-action: manipulation;
  text-align: center;
}
.transform-btn:hover:not(:disabled) {
  background: #e3f2fd;
  border-color: #1da1f2;
  color: #0c63e4;
}
.transform-btn.active {
  background: #1da1f2;
  border-color: #1da1f2;
  color: white;
}
.transform-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* ===== TEXT CONTROLS ===== */
.text-controls {
  padding: 0.75rem;
  background: #f9f9f9;
  border-radius: 10px;
  border: 1px solid #e0e0e0;
}

.textbox-tabs-row {
  display: flex;
  align-items: flex-start;
  gap: 0.4rem;
  margin-bottom: 0.75rem;
}

.textbox-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
  flex: 1;
}

.tb-tab {
  display: flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.35rem 0.6rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: white;
  color: #444;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.15s, border-color 0.15s, color 0.15s;
  touch-action: manipulation;
}
.tb-tab:hover:not(:disabled) {
  background: #e8f5e9;
  border-color: #4caf50;
  color: #2e7d32;
}
.tb-tab.active {
  background: #1da1f2;
  border-color: #1da1f2;
  color: white;
}
.tb-tab-num {
  font-size: 0.72rem;
  opacity: 0.75;
  font-weight: 700;
}
.tb-tab-preview {
  max-width: 70px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.textbox-tab-actions {
  display: flex;
  gap: 0.3rem;
  flex-shrink: 0;
}

.tab-action-btn {
  width: 2.2rem;
  height: 2.2rem;
  border-radius: 6px;
  border: none;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  touch-action: manipulation;
  transition: background-color 0.15s;
}
.tab-add {
  width: auto;
  height: 2.2rem;
  padding: 0 0.65rem;
  gap: 0.35rem;
  background-color: #e8f5e9;
  color: #2e7d32;
  white-space: nowrap;
}
.tab-add:hover:not(:disabled) { background-color: #c8e6c9; }
.tab-add:disabled { background-color: #f5f5f5; color: #a0a0a0; cursor: not-allowed; }

.tab-remove {
  background-color: #fce4e4;
  color: #d32f2f;
}
.tab-remove:hover:not(:disabled) { background-color: #f8caca; }
.tab-remove:disabled { background-color: #f5f5f5; color: #a0a0a0; cursor: not-allowed; }

.tab-add-img {
  width: auto;
  height: 2.2rem;
  padding: 0 0.65rem;
  gap: 0.35rem;
  background-color: #e3f2fd;
  color: #1565c0;
  font-size: 1.2rem;
  white-space: nowrap;
}
.tab-add-img:hover:not(:disabled) { background-color: #bbdefb; }
.tab-add-img:disabled { background-color: #f5f5f5; color: #a0a0a0; cursor: not-allowed; }
.tab-action-icon {
  font-size: 1.1rem;
  line-height: 1;
}
.tab-action-label {
  font-size: 0.8rem;
  font-weight: 600;
}

.textbox-controls {
  background: white;
  border-radius: 8px;
  padding: 0.75rem;
  border: 1px solid #ddd;
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
}

.tc-field-group {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.tc-field-row {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
  align-items: flex-end;
}

.tc-field-grow {
  flex: 1;
  min-width: 120px;
}

.tc-label {
  display: block;
  font-weight: 600;
  font-size: 0.82rem;
  color: #213547;
  margin-bottom: 0;
}

.tc-label-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.1rem;
}

.tc-value {
  font-size: 0.85rem;
  font-weight: 700;
  color: #1da1f2;
  min-width: 2.5rem;
  text-align: right;
}

.text-input-row {
  display: flex;
  gap: 0.35rem;
  align-items: center;
}

.text-input {
  flex: 1;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 0.9rem;
  width: 100%;
}
.text-input:focus {
  outline: none;
  border-color: #1da1f2;
  box-shadow: 0 0 0 2px rgba(29,161,242,0.15);
}

.emoji-toggle-btn {
  flex-shrink: 0;
  width: 2.4rem;
  height: 2.4rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: white;
  font-size: 1.2rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.15s, border-color 0.15s;
  touch-action: manipulation;
}
.emoji-toggle-btn:hover {
  background: #fff8e1;
  border-color: #ffc107;
}

.emoji-picker {
  border: 1px solid #ddd;
  border-radius: 8px;
  background: white;
  padding: 0.5rem;
  box-shadow: 0 4px 12px rgba(0,0,0,0.12);
  margin-top: 0.25rem;
}

.emoji-cats {
  display: flex;
  gap: 0.25rem;
  flex-wrap: wrap;
  margin-bottom: 0.5rem;
  padding-bottom: 0.4rem;
  border-bottom: 1px solid #eee;
}

.emoji-cat-btn {
  padding: 0.25rem 0.4rem;
  border: 1px solid transparent;
  border-radius: 6px;
  background: transparent;
  font-size: 1.1rem;
  cursor: pointer;
  transition: background-color 0.12s;
  touch-action: manipulation;
}
.emoji-cat-btn:hover { background: #f0f0f0; }
.emoji-cat-btn.active {
  background: #e3f2fd;
  border-color: #1da1f2;
}

.emoji-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(2rem, 1fr));
  gap: 0.15rem;
  max-height: 180px;
  overflow-y: auto;
}

.emoji-btn {
  padding: 0.25rem;
  border: none;
  border-radius: 4px;
  background: transparent;
  font-size: 1.3rem;
  cursor: pointer;
  text-align: center;
  line-height: 1;
  transition: background-color 0.1s;
  touch-action: manipulation;
}
.emoji-btn:hover { background: #f0f0f0; }

.tc-select {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 0.88rem;
  background: white;
  color: #213547;
}

.tc-num-input {
  width: 68px;
  text-align: center;
  padding: 0.5rem 0.25rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 0.9rem;
  -moz-appearance: textfield;
  appearance: textfield;
}
.tc-num-input::-webkit-outer-spin-button,
.tc-num-input::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }

.tc-num-input-sm {
  width: 52px;
  text-align: center;
  padding: 0.5rem 0.25rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 0.9rem;
  -moz-appearance: textfield;
  appearance: textfield;
}
.tc-num-input-sm::-webkit-outer-spin-button,
.tc-num-input-sm::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }

.color-row {
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.color-pick {
  width: 40px;
  height: 34px;
  border: 1px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
  padding: 2px;
  background: white;
  flex-shrink: 0;
}

.color-hex {
  font-size: 0.78rem;
  color: #666;
  font-family: monospace;
}

.style-toggles {
  display: flex;
  gap: 0.35rem;
  flex-wrap: wrap;
}

.style-btn {
  min-width: 2.4rem;
  height: 2.4rem;
  padding: 0 0.6rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: white;
  color: #444;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.15s, border-color 0.15s, color 0.15s;
  display: flex;
  align-items: center;
  justify-content: center;
  touch-action: manipulation;
}
.style-btn:hover:not(:disabled) {
  background: #f0f0f0;
  border-color: #bbb;
}
.style-btn.active {
  background: #1da1f2;
  border-color: #1da1f2;
  color: white;
}

.tc-range {
  width: 100%;
  accent-color: #1da1f2;
}

.slider-edge-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.slider-edge-row .tc-range {
  flex: 1;
  width: auto;
}
.slider-edge-btn {
  flex-shrink: 0;
  width: 2rem;
  height: 2rem;
  padding: 0;
  border-radius: 50%;
  border: 1px solid #ddd;
  background: #f0f0f0;
  color: #333;
  font-size: 1.1rem;
  font-weight: 700;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.15s;
  touch-action: manipulation;
  user-select: none;
}
.slider-edge-btn:hover:not(:disabled) { background: #e0e0e0; }
.slider-edge-btn:active:not(:disabled) { background: #c8c8c8; }

.style-font-row .style-field {
  flex-shrink: 0;
}
.style-font-row {
  flex-wrap: nowrap;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  padding-bottom: 0.2rem;
}
.style-font-row .tc-field-grow {
  min-width: 90px;
  flex: 1 1 110px;
}
.style-font-row .tc-select {
  min-width: 0;
  width: 100%;
}
.style-font-row .fontsize-field {
  flex-shrink: 0;
}

.reset-small-btn {
  padding: 0.2rem 0.55rem;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: #f0f0f0;
  color: #555;
  font-size: 0.78rem;
  font-weight: 600;
  cursor: pointer;
  margin-left: auto;
  transition: background-color 0.15s;
  touch-action: manipulation;
}
.reset-small-btn:hover { background: #e0e0e0; }

/* ===== UNIFIED PREVIEW ===== */
.preview-section { margin-top: 0.25rem; }

.unified-preview-wrapper {
  position: relative;
  width: 60%;
  margin: 0 auto;
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid #ddd;
  background: #111;
  line-height: 0;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

.unified-canvas {
  display: block;
  width: 100%;
  height: auto;
  cursor: crosshair;
  touch-action: none;
}
.unified-canvas.crop-dragging {
  cursor: move;
}

.preview-label {
  font-weight: 600;
  margin: 0 0 0.25rem;
  font-size: 0.9rem;
  color: #333;
}
.preview-dims { font-weight: 400; color: #888; font-size: 0.8rem; }
.preview-loading { text-align: center; padding: 0.5rem; font-size: 0.85rem; color: #666; }

/* ===== FORMAT SELECTOR ===== */
.format-selector {
  margin-bottom: 1.25rem;
  background: #f9f9f9;
  border-radius: 10px;
  padding: 0.75rem 1rem;
  border: 1px solid #e0e0e0;
}
.format-label { display: block; font-weight: 600; font-size: 0.9rem; margin-bottom: 0.5rem; color: #213547; }
.format-options { display: flex; gap: 0.5rem; }
.format-btn {
  flex: 1; display: flex; align-items: center; justify-content: center; gap: 0.4rem;
  padding: 0.6rem 1rem; border: 2px solid #ddd; border-radius: 8px;
  background: white; color: #444; font-weight: 600; font-size: 0.95rem;
  cursor: pointer; transition: all 0.2s; touch-action: manipulation;
}
.format-btn:hover:not(:disabled) { border-color: #adb5bd; background: #f0f0f0; }
.format-btn.active { border-color: #1da1f2; background: #e3f2fd; color: #0c63e4; }
.format-btn:disabled { opacity: 0.6; cursor: not-allowed; }
.format-icon { font-size: 1.1rem; }

/* ===== ZDJĘCIA Z LINKU ===== */
.link-media { margin-bottom: 1.25rem; }
.link-media-thumbs { display: flex; flex-wrap: wrap; gap: 0.5rem; margin: 0.5rem 0; }
.link-media-select { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-top: 0.5rem; }
.photo-thumb { position: relative; display: block; cursor: pointer; line-height: 0; }
.link-media-thumbs .photo-thumb img { width: 96px; height: 96px; object-fit: cover; border-radius: 8px; border: 3px solid #1da1f2; box-sizing: border-box; }
.link-media-thumbs .photo-thumb.off img { border-color: transparent; opacity: 0.4; }
.photo-thumb input { position: absolute; top: 6px; left: 6px; z-index: 1; width: 20px; height: 20px; margin: 0; cursor: pointer; }
.batch-thumbs { flex-basis: 100%; }

/* ===== META ===== */
.original-meta {
  margin-bottom: 1.25rem;
  background: #f9f9f9;
  border-radius: 10px;
  padding: 0.75rem 1rem;
  border: 1px solid #e0e0e0;
}
.original-meta h4 {
  margin: 0 0 0.5rem;
  font-size: 0.9rem;
  color: #213547;
  font-weight: 700;
}

.meta-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 0.35rem;
  font-size: 0.85rem;
  color: #555;
}
.meta-grid div {
  display: flex;
  gap: 0.4rem;
  align-items: baseline;
}
.meta-grid div span {
  font-weight: 600;
  color: #213547;
  white-space: nowrap;
  min-width: 7.5rem;
}

/* ===== RESULT AREA ===== */
.result-area {
  margin-top: 1.5rem;
  text-align: center;
}
.result-area img,
.result-area video {
  max-width: 100%;
  border-radius: 8px;
  border: 1px solid #ddd;
}

.result-meta-row {
  display: flex;
  gap: 1rem;
  margin: 1rem 0;
  text-align: left;
}

.result-meta-box {
  flex: 1;
  background: #f9f9f9;
  border: 1px solid #e0e0e0;
  border-radius: 10px;
  padding: 0.75rem 1rem;
}
.result-meta-box h4 {
  margin: 0 0 0.5rem;
  font-size: 0.9rem;
  color: #213547;
  font-weight: 700;
}

.result-meta-box .meta-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 0.35rem;
  font-size: 0.85rem;
  color: #555;
}
.result-meta-box .meta-grid div {
  display: flex;
  gap: 0.4rem;
  align-items: baseline;
}
.result-meta-box .meta-grid div span {
  font-weight: 600;
  color: #213547;
  white-space: nowrap;
  min-width: 7.5rem;
}

.result-actions {
  display: flex;
  gap: 0.75rem;
  justify-content: center;
  flex-wrap: wrap;
  margin-top: 0.5rem;
}

.download-btn {
  padding: 0.65rem 1.4rem;
  border: none;
  border-radius: 8px;
  background-color: #1da1f2;
  color: white;
  font-size: 0.95rem;
  font-weight: 700;
  cursor: pointer;
  transition: background-color 0.15s;
}
.download-btn:hover { background-color: #1a91da; }

.copy-info-btn {
  padding: 0.65rem 1.4rem;
  border: 1px solid #ccc;
  border-radius: 8px;
  background: white;
  color: #213547;
  font-size: 0.95rem;
  font-weight: 700;
  cursor: pointer;
  transition: background-color 0.15s, border-color 0.15s;
}
.copy-info-btn:hover { background: #f0f0f0; border-color: #bbb; }

/* ===== CLIPBOARD / SCHOWEK ===== */
.clipboard-section {
  margin: 1.5rem 0;
}

.clipboard-toggle-btn {
  width: 100%;
  padding: 0.75rem 1.2rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  background: white;
  color: #213547;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.2s;
  touch-action: manipulation;
}
.clipboard-toggle-btn:hover {
  background: #f0f0f0;
  border-color: #bbb;
}
.clipboard-toggle-btn.active {
  background: #e3f2fd;
  border-color: #1da1f2;
  color: #0c63e4;
}

.clipboard-panel {
  margin-top: 0.75rem;
  padding: 1rem;
  background: #f9f9f9;
  border-radius: 10px;
  border: 1px solid #e0e0e0;
}

.clipboard-info {
  background: white;
  padding: 0.75rem;
  border-radius: 8px;
  border: 1px solid #ddd;
  margin-bottom: 1rem;
  font-size: 0.85rem;
  line-height: 1.5;
}
.clipboard-info p {
  margin: 0.4rem 0;
}
.clipboard-info code {
  background: #f5f5f5;
  padding: 0.15rem 0.4rem;
  border-radius: 4px;
  font-family: 'Courier New', monospace;
  font-size: 0.82rem;
}

.clipboard-editor {
  margin-bottom: 1rem;
}

.clipboard-label {
  display: block;
  font-weight: 700;
  font-size: 0.9rem;
  color: #213547;
  margin-bottom: 0.5rem;
}

.clipboard-textarea {
  width: 100%;
  min-height: 120px;
  padding: 0.75rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-family: 'Courier New', monospace;
  font-size: 0.9rem;
  resize: vertical;
  box-sizing: border-box;
}
.clipboard-textarea:focus {
  outline: none;
  border-color: #1da1f2;
  box-shadow: 0 0 0 3px rgba(29,161,242,0.15);
}

.clipboard-clear-btn {
  margin-top: 0.5rem;
  padding: 0.5rem 1rem;
  border: 1px solid #d32f2f;
  border-radius: 6px;
  background: #fce4e4;
  color: #d32f2f;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s;
}
.clipboard-clear-btn:hover:not(:disabled) {
  background: #d32f2f;
  color: white;
}
.clipboard-clear-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.clipboard-insert-section {
  background: white;
  padding: 0.75rem;
  border-radius: 8px;
  border: 1px solid #ddd;
}

.insert-group {
  margin-bottom: 1rem;
}
.insert-group:last-child {
  margin-bottom: 0;
}

.insert-group-label {
  font-weight: 600;
  font-size: 0.85rem;
  color: #213547;
  margin-bottom: 0.5rem;
}

.insert-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.insert-btn {
  padding: 0.45rem 0.85rem;
  border: 1px solid #4caf50;
  border-radius: 6px;
  background: #e8f5e9;
  color: #2e7d32;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s;
  touch-action: manipulation;
}
.insert-btn:hover {
  background: #4caf50;
  color: white;
}

/* ===== IMAGE PREVIEW ===== */
.image-preview-box {
  background: #eee;
  border-radius: 6px;
  padding: 0.4rem;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 60px;
  margin-bottom: 0.3rem;
}
.change-img-btn {
  padding: 0.35rem 0.75rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  background: white;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.15s;
}
.change-img-btn:hover { background: #f0f0f0; }

/* ===== RESPONSIVE ===== */
@media (max-width: 600px) {
  .batch-add-row .batch-add-btn { padding: 0.5rem 0.7rem; font-size: 0.85rem; }
  .batch-add-row .batch-link-input { font-size: 16px; } /* 16px zapobiega zoomowaniu na iOS */
  .meta-grid,
  .result-meta-box .meta-grid {
    grid-template-columns: 1fr;
  }
  .format-options {
    flex-direction: column;
  }
  .unified-preview-wrapper {
    width: 100%;
  }
  .result-meta-row {
    flex-direction: column;
  }
  .transform-grid {
    grid-template-columns: 1fr;
  }

  .textbox-tabs-row {
    flex-wrap: nowrap;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    padding-bottom: 0.2rem;
  }
  .textbox-tabs {
    flex-wrap: nowrap;
  }

  .tc-field-row {
    flex-direction: column;
    gap: 0.5rem;
  }
  .tc-field-group {
    width: 100%;
  }

  .style-color-row {
    flex-direction: row;
    flex-wrap: nowrap;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    gap: 0.5rem;
    padding-bottom: 0.2rem;
  }
  .style-color-row .tc-field-group {
    width: auto;
    flex: 0 0 auto;
  }
  .style-color-row .tc-label {
    white-space: nowrap;
  }

  .tc-select,
  .text-input {
    width: 100%;
    max-width: 100%;
  }

  .btn-row {
    display: flex;
    align-items: center;
    gap: 0.35rem;
  }
  .tc-num-input,
  .tc-num-input-sm {
    min-width: 0;
    flex: 1;
    max-width: 100%;
  }
  .num-btn {
    flex-shrink: 0;
  }

  .color-row {
    flex-wrap: wrap;
    gap: 0.3rem;
  }
  .color-hex {
    font-size: 0.75rem;
    word-break: break-all;
  }

  .style-toggles {
    gap: 0.3rem;
  }
  .style-btn {
    min-width: 2.2rem;
    height: 2.2rem;
    font-size: 0.9rem;
  }

  .emoji-grid {
    grid-template-columns: repeat(auto-fill, minmax(1.8rem, 1fr));
    max-height: 140px;
  }
  .emoji-btn {
    font-size: 1.2rem;
    padding: 0.2rem;
  }

  .tc-label-row {
    flex-wrap: wrap;
    gap: 0.3rem;
  }
  .reset-small-btn {
    margin-left: 0;
  }
  .tab-add-img {
    font-size: 1rem;
    padding: 0 0.5rem;
  }
  .tab-add {
    font-size: 1rem;
    padding: 0 0.5rem;
  }
  .tab-action-label {
    font-size: 0.7rem;
  }
  .image-preview-box {
    min-height: 50px;
  }
  .slider-edge-btn {
    width: 2.3rem;
    height: 2.3rem;
    font-size: 1.25rem;
  }
  .theme-toggle-btn {
    padding: 0 0.6rem;
    font-size: 0.75rem;
  }
  .theme-label {
    display: none;
  }
}

/* ===== DARK MODE ===== */
.dark-mode .container {
  background-color: #181a1f;
  color: #e8e8e8;
}
.dark-mode .section-label { color: #e8e8e8; border-bottom-color: #3a3d44; }
.dark-mode .crop-controls,
.dark-mode .text-controls,
.dark-mode .transform-controls { background: #23262c; border-color: #3a3d44; }

.dark-mode .tb-tab { background: #2a2d34; border-color: #3a3d44; color: #cfcfcf; }
.dark-mode .tb-tab:hover:not(:disabled) { background: #1f3a26; border-color: #4caf50; color: #8fd99f; }
.dark-mode .tb-tab.active { background: #1da1f2; border-color: #1da1f2; color: #fff; }

.dark-mode .tab-add { background-color: #1f3a26; color: #8fd99f; }
.dark-mode .tab-add:hover:not(:disabled) { background-color: #2a4a32; }
.dark-mode .tab-add:disabled { background-color: #2a2d34; color: #6a6d74; }

.dark-mode .tab-remove { background-color: #3a1f1f; color: #ff9a9a; }
.dark-mode .tab-remove:hover:not(:disabled) { background-color: #4a2828; }
.dark-mode .tab-remove:disabled { background-color: #2a2d34; color: #6a6d74; }

.dark-mode .tab-add-img { background-color: #16415e; color: #8fd0ff; }
.dark-mode .tab-add-img:hover:not(:disabled) { background-color: #1d567a; }
.dark-mode .tab-add-img:disabled { background-color: #2a2d34; color: #6a6d74; }

.dark-mode .textbox-controls { background: #1f2228; border-color: #3a3d44; }
.dark-mode .tc-label { color: #e8e8e8; }
.dark-mode .tc-value { color: #5ec1f7; }

.dark-mode .text-input,
.dark-mode .tc-select,
.dark-mode .tc-num-input,
.dark-mode .tc-num-input-sm {
  background: #2a2d34;
  border-color: #3a3d44;
  color: #e8e8e8;
}
.dark-mode .text-input:focus { border-color: #1da1f2; }

.dark-mode input[type="text"],
.dark-mode input[type="number"] {
  background-color: #2a2d34;
  border: 1px solid #3a3d44;
  color: #e8e8e8;
}
.dark-mode input[type="text"]::placeholder,
.dark-mode input[type="number"]::placeholder {
  color: #8a8d94;
}
.dark-mode input[type="text"]:focus,
.dark-mode input[type="number"]:focus {
  outline: none;
  border-color: #1da1f2;
}

.dark-mode .emoji-toggle-btn { background: #2a2d34; border-color: #3a3d44; }
.dark-mode .emoji-toggle-btn:hover { background: #3a3422; border-color: #ffc107; }
.dark-mode .emoji-picker { background: #23262c; border-color: #3a3d44; }
.dark-mode .emoji-cats { border-bottom-color: #3a3d44; }
.dark-mode .emoji-cat-btn:hover { background: #3a3d44; }
.dark-mode .emoji-cat-btn.active { background: #16415e; border-color: #1da1f2; }
.dark-mode .emoji-btn:hover { background: #3a3d44; }

.dark-mode .color-pick { background: #2a2d34; border-color: #3a3d44; }
.dark-mode .color-hex { color: #aaa; }

.dark-mode .style-btn { background: #2a2d34; border-color: #3a3d44; color: #cfcfcf; }
.dark-mode .style-btn:hover:not(:disabled) { background: #3a3d44; border-color: #555; }
.dark-mode .style-btn.active { background: #1da1f2; border-color: #1da1f2; color: #fff; }

.dark-mode .num-btn { background-color: #3a3d44; color: #e8e8e8; }
.dark-mode .num-btn:hover:not(:disabled) { background-color: #4a4d54; }
.dark-mode .num-btn:active:not(:disabled) { background-color: #5a5d64; }
.dark-mode .num-btn:disabled { background-color: #2a2d34; color: #6a6d74; }

.dark-mode .slider-edge-btn { background: #2a2d34; border-color: #3a3d44; color: #cfcfcf; }
.dark-mode .slider-edge-btn:hover:not(:disabled) { background: #3a3d44; }
.dark-mode .slider-edge-btn:active:not(:disabled) { background: #4a4d54; }

.dark-mode .reset-small-btn { background: #2a2d34; border-color: #3a3d44; color: #cfcfcf; }
.dark-mode .reset-small-btn:hover { background: #3a3d44; }

.dark-mode .unified-preview-wrapper { border-color: #3a3d44; }
.dark-mode .preview-label { color: #e8e8e8; }
.dark-mode .preview-dims,
.dark-mode .preview-loading { color: #999; }
.dark-mode .crop-drag-hint { color: #777; }

.dark-mode .format-selector { background: #23262c; border-color: #3a3d44; }
.dark-mode .format-label { color: #e8e8e8; }
.dark-mode .format-btn { background: #2a2d34; border-color: #3a3d44; color: #cfcfcf; }
.dark-mode .format-btn:hover:not(:disabled) { background: #3a3d44; border-color: #555; }
.dark-mode .format-btn.active { background: #16415e; border-color: #1da1f2; color: #8fd0ff; }

.dark-mode .original-meta,
.dark-mode .result-meta-box { background: #23262c; border-color: #3a3d44; }
.dark-mode .original-meta h4,
.dark-mode .result-meta-box h4 { color: #e8e8e8; }
.dark-mode .meta-grid,
.dark-mode .result-meta-box .meta-grid { color: #b0b0b0; }
.dark-mode .meta-grid div span,
.dark-mode .result-meta-box .meta-grid div span {color: #e8e8e8; }
.dark-mode .size-estimate label { color: #b0b0b0; }
.dark-mode .estimate-display { color: #e8e8e8; }
.dark-mode .estimate-value { color: #5ec1f7; }
.dark-mode .estimate-note { color: #999; }
.dark-mode .estimate-confidence { color: #aaa; }

.dark-mode .download-btn { background-color: #1da1f2; color: #fff; }
.dark-mode .download-btn:hover { background-color: #1a91da; }
.dark-mode .copy-info-btn { background: #2a2d34; border-color: #3a3d44; color: #e8e8e8; }
.dark-mode .copy-info-btn:hover { background: #3a3d44; border-color: #555; }

.dark-mode .image-preview-box { background: #2a2d34; }
.dark-mode .change-img-btn { background: #2a2d34; border-color: #3a3d44; color: #e8e8e8; }
.dark-mode .change-img-btn:hover { background: #3a3d44; }

.dark-mode .theme-toggle-btn { background-color: #2a2d34; color: #e8e8e8; }
.dark-mode .theme-toggle-btn:hover { background-color: #3a3d44; }

.dark-mode .transform-btn { background: #2a2d34; border-color: #3a3d44; color: #cfcfcf; }
.dark-mode .transform-btn:hover:not(:disabled) { background: #16415e; border-color: #1da1f2; color: #8fd0ff; }
.dark-mode .transform-btn.active { background: #1da1f2; border-color: #1da1f2; color: #fff; }
.dark-mode .transform-btn:disabled { background: #2a2d34; color: #6a6d74; }

.dark-mode .clipboard-toggle-btn {
  background: #2a2d34;
  border-color: #3a3d44;
  color: #e8e8e8;
}
.dark-mode .clipboard-toggle-btn:hover {
  background: #3a3d44;
  border-color: #555;
}
.dark-mode .clipboard-toggle-btn.active {
  background: #16415e;
  border-color: #1da1f2;
  color: #8fd0ff;
}

.dark-mode .clipboard-panel {
  background: #23262c;
  border-color: #3a3d44;
}

.dark-mode .clipboard-info {
  background: #1f2228;
  border-color: #3a3d44;
}
.dark-mode .clipboard-info code {
  background: #2a2d34;
  color: #5ec1f7;
}

.dark-mode .clipboard-label {
  color: #e8e8e8;
}

.dark-mode .clipboard-textarea {
  background: #2a2d34;
  border-color: #3a3d44;
  color: #e8e8e8;
}
.dark-mode .clipboard-textarea:focus {
  border-color: #1da1f2;
}

.dark-mode .clipboard-clear-btn {
  background: #3a1f1f;
  border-color: #ff9a9a;
  color: #ff9a9a;
}
.dark-mode .clipboard-clear-btn:hover:not(:disabled) {
  background: #d32f2f;
  color: white;
}

.dark-mode .clipboard-insert-section {
  background: #1f2228;
  border-color: #3a3d44;
}

.dark-mode .insert-group-label {
  color: #e8e8e8;
}

.dark-mode .insert-btn {
  background: #1f3a26;
  border-color: #4caf50;
  color: #8fd99f;
}
.dark-mode .insert-btn:hover {
  background: #4caf50;
  color: white;
}

.dark-mode .batch-panel { background: #23262c; border-color: #3a3d44; }
.dark-mode .batch-hint { color: #b0b0b0; }
.dark-mode .batch-status-message { background: #3a3320; border-color: #6b5a1e; color: #ffd54f; }
.dark-mode .batch-queue { background: #1f2228; border-color: #3a3d44; }
.dark-mode .batch-queue-header { background: #2a2d34; border-color: #3a3d44; color: #e8e8e8; }
.dark-mode .batch-item { border-color: #3a3d44; }
.dark-mode .batch-item-label { color: #e8e8e8; }
.dark-mode .batch-item-duration { color: #7a7a7a; }
.dark-mode .batch-item-error { color: #ff9a9a; }
.dark-mode .batch-status-error .batch-item-label { color: #ff9a9a; }
.dark-mode .batch-item-dl,
.dark-mode .batch-item-remove {
  background: #2a2d34;
  border-color: #3a3d44;
  color: #e8e8e8;
}
.dark-mode .batch-item-dl:hover { border-color: #1da1f2; color: #5ec1f7; }
.dark-mode .batch-item-remove:hover:not(:disabled) { border-color: #ff9a9a; color: #ff9a9a; }
</style>

<style>
html.dark-mode,
html.dark-mode body,
html.dark-mode #app {
  background-color: #181a1f !important;
  color: #e8e8e8 !important;
}
</style>
