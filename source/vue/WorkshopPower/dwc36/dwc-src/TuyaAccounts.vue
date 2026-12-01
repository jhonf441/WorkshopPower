<template>
	<!-- the Tuya cloud accounts, apart from the meters: they only serve to get the meters' keys, and there can be several -->
	<v-card outlined class="accounts pa-3 mb-3">
		<div class="accounts-head">
			<v-icon aria-hidden="true">mdi-cloud-key-outline</v-icon>
			<div class="accounts-title">
				<div class="text-subtitle-2">{{ $t('plugins.WorkshopPower.meterConfig.accounts_title') }}</div>
				<div class="text-caption grey--text">{{ accounts.length ? $t('plugins.WorkshopPower.meterConfig.accounts_sub') : $t('plugins.WorkshopPower.meterConfig.accounts_none') }}</div>
			</div>
			<v-btn small outlined color="primary" :aria-expanded="adding ? 'true' : 'false'" @click="adding = !adding">
				<v-icon small left>{{ adding ? 'mdi-chevron-up' : 'mdi-plus' }}</v-icon>{{ $t(adding ? 'plugins.WorkshopPower.meterConfig.cancel_editor' : 'plugins.WorkshopPower.meterConfig.add_account') }}
			</v-btn>
		</div>

		<div v-for="a in accounts" :key="a.account" class="account-row">
			<b class="text-body-2">{{ a.name }}</b>
			<span class="text-caption grey--text">{{ a.access_id }} &middot; {{ regionName(a.region) }}</span>
			<v-spacer />
			<wf-action-button
				:action="removeActOf(a.account)" danger :label="$t('plugins.WorkshopPower.meterConfig.remove_account')"
				:arm-label="$t('plugins.WorkshopPower.meterConfig.remove_account_again')" @run="remove(a.account)"
			/>
		</div>

		<div v-if="adding" class="account-form">
			<ol class="text-body-2 account-steps">
				<li>{{ $t('plugins.WorkshopPower.meterConfig.pair_with_the_phone') }}</li>
				<li>{{ $t('plugins.WorkshopPower.meterConfig.create_a_free_account_at') }} <b>platform.tuya.com</b> &rarr; <i>{{ $t('plugins.WorkshopPower.meterConfig.cloud_create_cloud_project') }}</i>
					{{ $t('plugins.WorkshopPower.meterConfig.your_account_s_region_e_g') }} <i>Western America</i>).</li>
				<li>{{ $t('plugins.WorkshopPower.meterConfig.in_the_project') }} <i>Devices &rarr; Link App Account</i> {{ $t('plugins.WorkshopPower.meterConfig.and_scan_the_qr_with_the') }}</li>
				<li>{{ $t('plugins.WorkshopPower.meterConfig.copy_the') }} <b>Access ID</b> {{ $t('plugins.WorkshopPower.meterConfig.and_the') }} <b>Access Secret</b> {{ $t('plugins.WorkshopPower.meterConfig.of_the_project_tab') }} <i>Overview</i>).</li>
			</ol>
			<v-row dense>
				<v-col cols="12" sm="6">
					<wf-field id="ta-name" :label="$t('plugins.WorkshopPower.meterConfig.account_name')">
						<v-text-field id="ta-name" v-model.trim="draft.name" :aria-label="$t('plugins.WorkshopPower.meterConfig.account_name')" dense outlined hide-details autocomplete="off" />
					</wf-field>
				</v-col>
				<v-col cols="12" sm="6">
					<wf-field id="ta-region" :label="$t('plugins.WorkshopPower.meterConfig.region')">
						<v-select id="ta-region" v-model="draft.region" :items="regions" :aria-label="$t('plugins.WorkshopPower.meterConfig.region')" dense outlined hide-details />
					</wf-field>
				</v-col>
				<v-col cols="12" sm="6">
					<wf-field id="ta-id" label="Access ID">
						<v-text-field id="ta-id" v-model.trim="draft.access_id" aria-label="Access ID" dense outlined hide-details autocomplete="off" />
					</wf-field>
				</v-col>
				<v-col cols="12" sm="6">
					<wf-field id="ta-secret" label="Access Secret">
						<v-text-field id="ta-secret" v-model.trim="draft.secret" aria-label="Access Secret" type="password" dense outlined hide-details autocomplete="new-password" />
					</wf-field>
				</v-col>
			</v-row>
			<div class="d-flex align-center flex-wrap mt-3" style="gap:8px">
				<wf-action-button :action="addAct" main :disabled="!complete" :label="$t('plugins.WorkshopPower.meterConfig.save_account')" @run="add()" />
				<span v-if="!complete" class="text-caption grey--text">{{ $t('plugins.WorkshopPower.meterConfig.account_needs') }}</span>
			</div>
			<wf-result class="mt-2" :action="addAct" :text="failure(addAct)" @retry="addAct.retry()" />
		</div>
	</v-card>
</template>

<script>
'use strict'

import i18n from '../../i18n'
import { api } from './workshop-api.js'
import { isRefusal, refusalNow } from './session-refusal.js' // a refusal told by its cause
import WfField from './WfField.vue' // vue/_shared36
import WfActionButton from './WfActionButton.vue' // vue/_shared36
import WfResult from './WfResult.vue' // vue/_shared36
import { createAction } from './workshop-action.js' // vue/_shared36

const REGIONS = [
	{ text: 'Western America', value: 'us' }, { text: 'Eastern America', value: 'us-e' }, { text: 'Central Europe', value: 'eu' },
	{ text: 'Western Europe', value: 'eu-w' }, { text: 'China', value: 'cn' }, { text: 'India', value: 'in' }
]
const EMPTY = () => ({ name: '', region: 'us', access_id: '', secret: '' })

export default {
	components: { WfField, WfActionButton, WfResult },
	props: {
		// as meter.get answers them: { account, name, region, access_id (masked) }
		accounts: { type: Array, default: () => [] }
	},
	data() {
		return {
			regions: REGIONS,
			adding: false,
			draft: EMPTY(),
			addAct: createAction({ run: () => this.doAdd() }),
			removeActs: {}
		}
	},
	computed: {
		complete() {
			return !!(this.draft.access_id && this.draft.secret)
		}
	},
	methods: {
		regionName(value) {
			const r = REGIONS.find(x => x.value === value)
			return r ? r.text : value
		},
		removeActOf(account) {
			if (!this.removeActs[account]) {
				this.removeActs[account] = createAction({ run: () => this.doRemove(account), arm: 'double' })
			}
			return this.removeActs[account]
		},
		add() {
			this.addAct.run({})
		},
		remove(account) {
			this.removeActOf(account).run({})
		},
		failure(act) {
			const e = act.state === 'error' ? act.error : null
			if (!e) return ''
			return isRefusal(e) ? refusalNow(e, 'technician') : String(e.message || e)
		},
		async doAdd() {
			const args = { access_id: this.draft.access_id, secret: this.draft.secret, region: this.draft.region }
			if (this.draft.name) args.name = this.draft.name
			const r = await api('meter.cloud', args)
			if (!r.ok) throw new Error(r.error || 'error')
			this.draft = EMPTY()
			this.adding = false
			this.$emit('listed', r)
			return { text: i18n.t('plugins.WorkshopPower.meterConfig.saved') }
		},
		async doRemove(account) {
			const r = await api('meter.cloud', { account, forget: true })
			if (!r.ok) throw new Error(r.error || 'error')
			this.$emit('removed', r)
		}
	}
}
</script>

<style scoped>
.accounts {
	border-radius: 10px;
}
.accounts-head,
.account-row {
	display: flex;
	align-items: center;
	flex-wrap: wrap;
	gap: 8px;
}
.accounts-title {
	flex: 1 1 200px;
	min-width: 0;
}
.account-row {
	margin-top: 8px;
	padding-top: 8px;
	border-top: 1px solid rgba(128, 128, 128, 0.18);
}
.account-form {
	margin-top: 12px;
	padding-top: 12px;
	border-top: 1px solid rgba(128, 128, 128, 0.25);
}
.account-steps {
	padding-left: 18px;
	margin-bottom: 12px;
}
.account-steps li {
	margin-bottom: 4px;
}
</style>
