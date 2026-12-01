<template>
	<!-- which meter the figures and charts of this section are of, always in sight, with what "Total" adds up -->
	<div v-if="meters.length > 1" class="picker mb-3">
		<div class="picker-row">
			<span class="text-body-2">{{ $t('plugins.WorkshopPower.consumption.picker_label') }}</span>
			<v-btn-toggle :value="shown" dense color="primary" class="picker-toggle" @change="pick($event)">
				<v-btn small value="total">{{ $t('plugins.WorkshopPower.consumption.total') }}</v-btn>
				<v-btn v-for="m in meters" :key="m.key" small :value="m.key">{{ m.name }}</v-btn>
			</v-btn-toggle>
		</div>
		<div class="text-caption grey--text mt-1">{{ meaning }}</div>
	</div>
</template>

<script>
export default {
	props: {
		value: { type: String, default: '' }, // '' = the main one, 'total' or the key of a meter
		meters: { type: Array, default: () => [] } // consumptionCurrent.meters
	},
	computed: {
		main() {
			return this.meters.find(m => m.feeds_pi) || this.meters[0] || null
		},
		shown() {
			return this.value || (this.main ? this.main.key : '')
		},
		meaning() {
			const k = 'plugins.WorkshopPower.consumption.'
			if (this.shown === 'total') {
				const own = this.meters.filter(m => !m.inside_of).map(m => m.name).join(' + ')
				const inner = this.meters.filter(m => m.inside_of).map(m => m.name).join(', ')
				return this.$t(k + 'picker_total', { names: own }) + (inner ? ' ' + this.$t(k + 'picker_inside', { names: inner }) : '')
			}
			const m = this.meters.find(x => x.key === this.shown)
			return m ? this.$t(k + 'picker_one', { name: m.name }) : ''
		}
	},
	methods: {
		pick(v) {
			// a second touch on the chosen button gives undefined: the choice stays
			if (v) this.$emit('input', v)
		}
	}
}
</script>

<style scoped>
.picker-row {
	display: flex;
	align-items: center;
	flex-wrap: wrap;
	gap: 8px;
}
.picker-toggle {
	flex-wrap: wrap;
	height: auto;
}
</style>
