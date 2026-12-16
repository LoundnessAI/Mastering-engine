import { createStereoWidth } from "@/lib/stereo-width";

const clamp = (value, min, max) => Math.min(max, Math.max(min, value));

export const TARGETS = [
  {
    id: "streaming",
    name: "Streaming",
    tagline: "Spotify · Apple Music",
    targetRmsDb: -15,
    ceilingDb: -1,
    highpassFreq: 28,
    lowShelfFreq: 110,
    lowShelfDb: 0.8,
    presenceFreq: 3200,
    presenceDb: 1.2,
    airFreq: 12000,
    airDb: 1.0,
    ratio: 2.4,
    attack: 0.02,
    release: 0.25,
    width: 1,
  },
  {
    id: "club",
    name: "Club",
    tagline: "Systèmes puissants",
    targetRmsDb: -11.5,
    ceilingDb: -0.3,
    highpassFreq: 30,
    lowShelfFreq: 95,
    lowShelfDb: 2.4,
    presenceFreq: 2600,
    presenceDb: 1.8,
    airFreq: 11000,
    airDb: 0.4,
    ratio: 3.6,
    attack: 0.01,
    release: 0.16,
    width: 1.15,
  },
  {
    id: "vinyl",
    name: "Vinyle",
    tagline: "Pressage vinyle",
    targetRmsDb: -16,
    ceilingDb: -2,
    highpassFreq: 40,
    lowShelfFreq: 120,
    lowShelfDb: -0.6,
    presenceFreq: 3000,
    presenceDb: 0.8,
    airFreq: 10000,
    airDb: -1.2,
    ratio: 1.8,
    attack: 0.03,
    release: 0.35,
    width: 0.95,
  },
  {
    id: "warm",
    name: "Chaleureux",
    tagline: "Voix & acoustique",
    targetRmsDb: -16.5,
    ceilingDb: -1.5,
    highpassFreq: 32,
    lowShelfFreq: 140,
    lowShelfDb: 1.6,
    presenceFreq: 2400,
    presenceDb: 0.6,
    airFreq: 13000,
    airDb: 1.4,
    ratio: 2.0,
    attack: 0.025,
    release: 0.3,
    width: 1.05,
  },
];

export async function decodeAudioFile(file) {
  const arrayBuffer = await file.arrayBuffer();
  const AudioCtx = window.AudioContext || window.webkitAudioContext;
  const ctx = new AudioCtx();
  try {
    return await ctx.decodeAudioData(arrayBuffer);
  } finally {
    if (ctx.close) ctx.close();
  }
}

export function analyzeBuffer(buffer) {
  const channels = [];
  for (let c = 0; c < buffer.numberOfChannels; c += 1) channels.push(buffer.getChannelData(c));

  const total = buffer.length * channels.length;
  const stride = Math.max(1, Math.floor(total / 4000000));
  let peak = 0;
  let sumSq = 0;
  let count = 0;

  channels.forEach((data) => {
    for (let i = 0; i < data.length; i += stride) {
      const value = data[i];
      const abs = Math.abs(value);
      if (abs > peak) peak = abs;
      sumSq += value * value;
      count += 1;
    }
  });

  const rms = Math.sqrt(sumSq / Math.max(1, count));
  const peakDb = 20 * Math.log10(Math.max(peak, 1e-6));
  const rmsDb = 20 * Math.log10(Math.max(rms, 1e-6));

  return {
    peakDb,
    rmsDb,
    crestDb: peakDb - rmsDb,
    duration: buffer.duration,
    sampleRate: buffer.sampleRate,
    channels: buffer.numberOfChannels,
  };
}

function applyCeiling(buffer, ceilingDb) {
  const ceiling = Math.pow(10, ceilingDb / 20);
  let peak = 0;
  for (let c = 0; c < buffer.numberOfChannels; c += 1) {
    const data = buffer.getChannelData(c);
    for (let i = 0; i < data.length; i += 1) {
      const abs = Math.abs(data[i]);
      if (abs > peak) peak = abs;
    }
  }
  if (peak <= ceiling || peak === 0) return;
  const gain = ceiling / peak;
  for (let c = 0; c < buffer.numberOfChannels; c += 1) {
    const data = buffer.getChannelData(c);
    for (let i = 0; i < data.length; i += 1) data[i] *= gain;
  }
}

/**
 * Analyse the source, then render the mastering chain twice: a measured pass
 * to decide the makeup gain, then the final pass with the limiter engaged.
 */
export async function renderMaster(buffer, target, onStep, options = {}) {
  const sourceStats = analyzeBuffer(buffer);
  const eq = (options.eq ?? []).filter((band) => Number(band.gain) !== 0 && !band.bypass);

  const renderPass = async (makeupDb, limiterOn) => {
    const ctx = new OfflineAudioContext(buffer.numberOfChannels, buffer.length, buffer.sampleRate);
    const source = ctx.createBufferSource();
    source.buffer = buffer;

    const highpass = ctx.createBiquadFilter();
    highpass.type = "highpass";
    highpass.frequency.value = target.highpassFreq;
    highpass.Q.value = 0.707;

    const low = ctx.createBiquadFilter();
    low.type = "lowshelf";
    low.frequency.value = target.lowShelfFreq;
    low.gain.value = target.lowShelfDb;

    const presence = ctx.createBiquadFilter();
    presence.type = "peaking";
    presence.frequency.value = target.presenceFreq;
    presence.Q.value = 0.9;
    presence.gain.value = target.presenceDb;

    const air = ctx.createBiquadFilter();
    air.type = "highshelf";
    air.frequency.value = target.airFreq;
    air.gain.value = target.airDb;

    const comp = ctx.createDynamicsCompressor();
    comp.threshold.value = clamp(sourceStats.rmsDb + 1, -40, -6);
    comp.knee.value = 10;
    comp.ratio.value = target.ratio;
    comp.attack.value = target.attack;
    comp.release.value = target.release;

    const makeup = ctx.createGain();
    makeup.gain.value = Math.pow(10, makeupDb / 20);

    source.connect(highpass);
    highpass.connect(low);
    low.connect(presence);
    presence.connect(air);

    // Égaliseur du studio : une bande peaking par fréquence réglée.
    let head = air;
    eq.forEach((band) => {
      const bell = ctx.createBiquadFilter();
      bell.type = band.type ?? "peaking";
      bell.frequency.value = clamp(band.freq, 20, 20000);
      bell.Q.value = band.q ?? 1;
      bell.gain.value = clamp(band.gain, -12, 12);
      head.connect(bell);
      head = bell;
    });

    // Image stéréo : largeur en mid/side, juste avant la compression.
    // La fenêtre du mix peut imposer sa propre largeur via options.width.
    const width = Number(options.width ?? target.width ?? 1);
    if (width !== 1 && buffer.numberOfChannels >= 2) {
      const stage = createStereoWidth(ctx, width);
      head.connect(stage.input);
      head = stage.output;
    }

    head.connect(comp);
    comp.connect(makeup);

    let tail = makeup;
    if (limiterOn) {
      const limiter = ctx.createDynamicsCompressor();
      limiter.threshold.value = target.ceilingDb - 1.5;
      limiter.knee.value = 0;
      limiter.ratio.value = 20;
      limiter.attack.value = 0.001;
      limiter.release.value = 0.08;
      tail.connect(limiter);
      tail = limiter;
    }
    tail.connect(ctx.destination);

    source.start(0);
    return ctx.startRendering();
  };

  onStep?.("Application de la chaîne de mastering");
  const measured = await renderPass(0, false);
  const measuredStats = analyzeBuffer(measured);
  const gainDb = clamp(target.targetRmsDb - measuredStats.rmsDb, -3, 14);

  onStep?.("Rendu final et contrôle du niveau");
  const rendered = await renderPass(gainDb, true);
  applyCeiling(rendered, target.ceilingDb);

  return {
    buffer: rendered,
    stats: analyzeBuffer(rendered),
    gainDb,
    sourceStats,
  };
}

export function formatTime(seconds) {
  if (!Number.isFinite(seconds) || seconds < 0) return "0:00";
  const minutes = Math.floor(seconds / 60);
  const rest = Math.floor(seconds % 60);
  return `${minutes}:${String(rest).padStart(2, "0")}`;
}

export function formatDb(value, digits = 1) {
  if (!Number.isFinite(value)) return "—";
  return `${value > 0 ? "+" : ""}${value.toFixed(digits)} dB`;
}

/**
 * A short synthesized loop so the studio can be tried without a file.
 */
export function createDemoBuffer() {
  const sampleRate = 44100;
  const duration = 8;
  const length = sampleRate * duration;
  const left = new Float32Array(length);
  const right = new Float32Array(length);
  const beat = 0.5;
  const chords = [
    [110, 164.81, 220, 277.18],
    [98, 146.83, 196, 246.94],
    [123.47, 185, 246.94, 311.13],
    [110, 164.81, 220, 329.63],
  ];

  for (let i = 0; i < length; i += 1) {
    const t = i / sampleRate;
    const chord = chords[Math.floor(t / 2) % chords.length];
    let pad = 0;
    chord.forEach((freq, index) => {
      pad += Math.sin(2 * Math.PI * freq * t + index * 0.7);
    });
    const swell = 0.55 + 0.45 * Math.sin(Math.PI * ((t % 2) / 2));
    const value = pad * 0.045 * swell;
    left[i] += value;
    right[i] += value * 0.92;
  }

  const addNote = (startSec, durSec, freq, amp, decay) => {
    const start = Math.floor(startSec * sampleRate);
    const count = Math.floor(durSec * sampleRate);
    for (let i = 0; i < count && start + i < length; i += 1) {
      const t = i / sampleRate;
      const env = Math.min(1, t * 120) * Math.exp(-t * decay);
      const value =
        (Math.sin(2 * Math.PI * freq * t) + 0.35 * Math.sin(4 * Math.PI * freq * t)) * env * amp;
      left[start + i] += value;
      right[start + i] += value;
    }
  };

  for (let b = 0; b < duration / beat; b += 1) {
    const start = b * beat;
    const chord = chords[Math.floor(start / 2) % chords.length];

    const kickStart = Math.floor(start * sampleRate);
    for (let i = 0; i < sampleRate * 0.2 && kickStart + i < length; i += 1) {
      const t = i / sampleRate;
      const freq = 45 + 90 * Math.exp(-t * 26);
      const env = Math.exp(-t * 14);
      const value = Math.sin(2 * Math.PI * freq * t) * env * 0.75;
      left[kickStart + i] += value;
      right[kickStart + i] += value;
    }

    addNote(start, 0.42, chord[0] / 2, 0.3, 5);

    const hatStart = Math.floor((start + beat / 2) * sampleRate);
    for (let i = 0; i < sampleRate * 0.05 && hatStart + i < length; i += 1) {
      const env = Math.exp(-(i / sampleRate) * 110);
      const value = (Math.random() * 2 - 1) * env * 0.16;
      left[hatStart + i] += value;
      right[hatStart + i] += value * 0.7;
    }
  }

  let peak = 0;
  for (let i = 0; i < length; i += 1) {
    peak = Math.max(peak, Math.abs(left[i]), Math.abs(right[i]));
  }
  const gain = peak > 0 ? 0.5 / peak : 1;
  for (let i = 0; i < length; i += 1) {
    left[i] *= gain;
    right[i] *= gain;
  }

  const buffer = new AudioBuffer({ length, numberOfChannels: 2, sampleRate });
  buffer.copyToChannel(left, 0);
  buffer.copyToChannel(right, 1);
  return buffer;
}
