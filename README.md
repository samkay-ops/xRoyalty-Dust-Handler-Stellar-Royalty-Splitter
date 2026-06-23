# xRoyalty-Dust-Handler-Stellar-Royalty-Splitter
// Dust handling example in distribution service function calculateDistribution(amounts: number[], total: number) {   const distributed = amounts.map(a => Math.floor(a * total));   const dust = total - distributed.reduce((sum, v) => sum + v, 0);   return { distributed, dust }; // sweep dust to next cycle }
