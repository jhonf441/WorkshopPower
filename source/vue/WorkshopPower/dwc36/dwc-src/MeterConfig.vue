<template>
	<div class="meter-config">
		<tuya-accounts :accounts="accounts" @listed="onListed" @removed="onAccountRemoved" />
		<!-- Meters: one card each, the editor is a block of its own -->
		<div class="meter-current">
			<v-icon :color="live ? 'success' : 'grey'" class="mr-2" aria-hidden="true">mdi-meter-electric-outline</v-icon>
			<div class="flex-grow-1 text-body-2" :class="!meters.length && queried ? 'warning--text' : ''">
				{{ querying ? $t('plugins.WorkshopPower.meterConfig.querying') : meters.length ? (meters.length === 1 ? $t('plugins.WorkshopPower.meterConfig.one_meter') : $t('plugins.WorkshopPower.meterConfig.n_meters', { n: meters.length })) : (queried ? $t('plugins.WorkshopPower.meterConfig.no_meter_is_configured_add_one') : queryError ? '' : $t('plugins.WorkshopPower.meterConfig.couldn_t_query_the_meter')) }}
			</div>
			<v-btn small color="primary" outlined :disabled="open && isNew" @click="newMeter()"><v-icon small left>mdi-plus</v-icon>{{ $t('plugins.WorkshopPower.meterConfig.add_meter') }}</v-btn>
		</div>
		<!-- the read of the meters was refused or failed: the cause in a sentence, never an empty list -->
		<error-notice v-if="queryError" :error="queryError" retry class="mb-2" @retry="query()" />
		<div class="mlist">
			<meter-card
				v-for="(m, i) in meters" :key="m.key" :meter="m" :reading="readingOf(m)" :selected="open && sel === m.key"
				:inside-name="m.inside_of ? nameOf(m.inside_of) : ''" :style="{ order: i * 2 }" @edit="edit(m)"
			/>
			<!-- the editor sits right under the card being edited, or at the end for a new meter -->
			<v-expand-transition>
				<div v-show="open" class="editor-wrap" :style="{ order: editorOrder }">
					<div v-if="isNew && meters.length" class="editor-divider"><span>{{ $t('plugins.WorkshopPower.meterConfig.divider_new') }}</span></div>
					<v-card outlined class="editor pa-0" :class="isNew ? 'editor-new' : 'editor-edit'">
						<!-- the editor is its own card: a new meter must not look like part of the one already added -->
						<div class="editor-head">
							<v-icon :color="isNew ? 'primary' : ''" aria-hidden="true">{{ isNew ? 'mdi-plus-circle-outline' : 'mdi-pencil' }}</v-icon>
							<div class="editor-titles">
								<div class="editor-title">
									<span class="text-subtitle-1">{{ isNew ? $t('plugins.WorkshopPower.meterConfig.new_meter_title') : $t('plugins.WorkshopPower.meterConfig.edit_meter_title', { name: currentSel ? currentSel.name : '' }) }}</span>
									<v-chip small :color="isNew ? 'primary' : ''">{{ isNew ? $t('plugins.WorkshopPower.meterConfig.new_badge') : $t('plugins.WorkshopPower.meterConfig.editing_badge') }}</v-chip>
								</div>
								<div class="text-caption grey--text">{{ isNew ? $t('plugins.WorkshopPower.meterConfig.new_meter_sub') : $t('plugins.WorkshopPower.meterConfig.edit_meter_sub') }}</div>
							</div>
							<v-btn icon small text :aria-label="$t('plugins.WorkshopPower.meterConfig.close_editor')" @click="closeEditor()"><v-icon>mdi-close</v-icon></v-btn>
						</div>
						<div class="editor-body">
				<!-- Paso 1: the search, always at hand: a meter paired again is updated from here -->
				<div class="step">
					<div class="step-num">1</div>
					<div class="step-body">
						<div class="step-title">{{ $t('plugins.WorkshopPower.meterConfig.find_your_meters') }}</div>
						<div class="text-body-2 mb-2">
							{{ $t('plugins.WorkshopPower.meterConfig.a_smart_meter_breaker_or_plug') }} <b>Tuya / Smart Life</b> {{ $t('plugins.WorkshopPower.meterConfig.that_shows_in_the_app') }}
							<b>{{ $t('plugins.WorkshopPower.meterConfig.power_w_voltage_v_and_current') }}</b>{{ $t('plugins.WorkshopPower.meterConfig.it_must_be_on_the_same') }} <b>{{ $t('plugins.WorkshopPower.meterConfig.fixed_ip') }}</b> {{ $t('plugins.WorkshopPower.meterConfig.on_the_router_dhcp_reservation_if') }}
						</div>
						<div v-if="!accounts.length" class="text-body-2 warning--text mb-2">{{ $t('plugins.WorkshopPower.meterConfig.search_without_account') }}</div>
						<v-btn small outlined color="primary" :loading="searching" @click="search()">
							<v-icon small left>mdi-radar</v-icon>{{ $t('plugins.WorkshopPower.meterConfig.search_meters') }}
						</v-btn>
						<div v-if="searched" class="text-caption mt-1" aria-live="polite">{{ searched }}</div>
						<div v-for="e in cloudErrors" :key="e.account" class="text-caption error--text mt-1">{{ e.name }}: {{ e.error }}</div>
						<div v-if="cloudError" class="text-caption error--text mt-1">{{ cloudError }}</div>
						<div v-if="searchError" class="text-caption error--text mt-1">{{ searchError }}</div>
						<div v-if="found || listed" class="mt-2">
							<div v-if="!rows.length" class="text-caption grey--text">
								{{ $t('plugins.WorkshopPower.meterConfig.none_found_check_that_it_s') }}
							</div>
							<div
								v-for="d in rows" :key="d.id + d.ip"
								class="encontrado" :class="{ 'found-sel': form.id === d.id }"
								role="button" tabindex="0" @click="pickFound(d)" @keydown.enter="pickFound(d)"
							>
								<v-icon small class="mr-2">mdi-wifi</v-icon>
								<span class="text-body-2">{{ d.name || $t('plugins.WorkshopPower.meterConfig.unknown_device') }}</span>
								<span class="text-caption grey--text ml-2 meter-data">{{ d.ip || $t('plugins.WorkshopPower.meterConfig.not_on_the_network') }} &middot; {{ d.id }} &middot; v{{ d.version || '?' }}</span>
								<v-chip v-if="d.account && accounts.length > 1" small outlined class="ml-2">{{ d.account }}</v-chip>
								<v-chip v-if="d.keyChanged" small class="ml-2" color="warning" text-color="black">{{ $t('plugins.WorkshopPower.meterConfig.paired_again') }}</v-chip>
								<v-chip v-if="configuredOf(d)" small class="ml-2" color="success" text-color="black">{{ $t('plugins.WorkshopPower.meterConfig.already_configured', { name: configuredOf(d).name }) }}</v-chip>
							</div>
						</div>
					</div>
				</div>

				<!-- Paso 2 -->
				<div class="step">
					<div class="step-num">2</div>
					<div class="step-body">
						<div class="step-title">{{ $t('plugins.WorkshopPower.meterConfig.meter_data') }}</div>
						<v-row dense>
							<v-col cols="12" sm="6">
								<wf-field id="mc-device-id" :label="$t('plugins.WorkshopPower.meterConfig.device_id')">
									<v-text-field id="mc-device-id" v-model.trim="form.id" :aria-label="$t('plugins.WorkshopPower.meterConfig.device_id')" dense outlined hide-details="auto" />
								</wf-field>
							</v-col>
							<v-col cols="12" sm="6">
								<wf-field id="mc-ip" label="IP">
									<v-text-field id="mc-ip" v-model.trim="form.ip" aria-label="IP" placeholder="192.168.1.50" dense outlined hide-details="auto" />
								</wf-field>
							</v-col>
							<v-col cols="12" sm="8">
								<wf-field id="mc-local-key" :label="$t('plugins.WorkshopPower.meterConfig.local_key_3')" :message="fromCloud ? $t('plugins.WorkshopPower.meterConfig.key_from_the_account') : sameId ? $t('plugins.WorkshopPower.meterConfig.leave_empty_to_keep_key') : ''">
									<v-text-field
										id="mc-local-key" v-model="form.key" :aria-label="$t('plugins.WorkshopPower.meterConfig.local_key_3')" dense outlined hide-details="auto"
										:type="viewKey ? 'text' : 'password'" autocomplete="off"
										:append-icon="viewKey ? 'mdi-eye-off' : 'mdi-eye'" @click:append="viewKey = !viewKey"
									/>
								</wf-field>
							</v-col>
							<v-col cols="12" sm="4">
								<wf-field id="mc-version" :label="$t('plugins.WorkshopPower.meterConfig.version')">
									<v-select id="mc-version" v-model="form.version" :items="versions" :aria-label="$t('plugins.WorkshopPower.meterConfig.version')" dense outlined hide-details="auto" />
								</wf-field>
							</v-col>
						</v-row>

							<help-fold class="mb-3" :items="[{ title: $t('plugins.WorkshopPower.meterConfig.device_id'), what: $t('plugins.WorkshopPower.meterConfig.id_field_hint') }, { title: $t('plugins.WorkshopPower.meterConfig.local_key_3'), what: $t('plugins.WorkshopPower.meterConfig.key_field_hint') }]" />
						<div v-if="pairedAgain" class="text-caption warning--text">{{ $t('plugins.WorkshopPower.meterConfig.paired_again_note') }}</div>
						<div v-else-if="replaces" class="text-caption warning--text">{{ $t('plugins.WorkshopPower.meterConfig.replaces_note', { name: currentSel.name }) }}</div>
						<div v-if="form.id && !canTest" class="text-caption warning--text">{{ $t('plugins.WorkshopPower.meterConfig.why_no_test') }}</div>
						<div class="actions">
								<v-btn small text @click="closeEditor()">{{ $t('plugins.WorkshopPower.meterConfig.cancel_editor') }}</v-btn>
								<v-spacer />
								<v-btn small outlined :loading="testing" :disabled="!canTest" @click="test()">
									<v-icon small left>mdi-connection</v-icon>{{ $t('plugins.WorkshopPower.meterConfig.test_connection') }}
								</v-btn>
								<wf-action-button :action="saveAct" main :disabled="!testOk" :label="$t('plugins.WorkshopPower.meterConfig.save_and_use')" @run="save()" />
							</div>
							<wf-result class="mt-2" :action="saveAct" :text="sayError(saveAct, 'could_not_save')" @retry="saveAct.retry()" />
							<div v-if="!testOk && canTest && !testing" class="text-caption grey--text mt-1 text-right">{{ $t('plugins.WorkshopPower.meterConfig.test_the_connection_first') }}</div>
							<div v-if="testResult" class="mt-3 result" :class="testResult.ok ? 'result-ok' : 'result-error'">
							<template v-if="testResult.ok">
								<v-icon small color="success" class="mr-1">mdi-check-circle</v-icon>
								<b>{{ $t('plugins.WorkshopPower.meterConfig.responds') }}</b>
								{{ testResult.reading.power_w.toFixed(0) }} W &middot; {{ testResult.reading.voltage_v.toFixed(1) }} V &middot;
								{{ testResult.reading.current_a.toFixed(2) }} A &middot; {{ $t('plugins.WorkshopPower.meterConfig.counter_kwh', { kwh: testResult.reading.energy_kwh.toFixed(2) }) }}
							</template>
							<template v-else>
								<v-icon small color="error" class="mr-1">mdi-alert-circle</v-icon>{{ testResult.error }}
							</template>
						</div>

						<div class="text-caption grey--text mt-3">
							{{ $t('plugins.WorkshopPower.meterConfig.changing_meters_doesn_t_lose_the') }} <b>{{ $t('plugins.WorkshopPower.meterConfig.shut_everything_down') }}</b> {{ $t('plugins.WorkshopPower.meterConfig.to_cut_the_power') }}
						</div>
						<wf-action-button v-if="currentSel" :action="forgetAct" danger :label="$t('plugins.WorkshopPower.meterConfig.remove_this_meter')" :arm-label="$t('plugins.WorkshopPower.meterConfig.tap_again_to_remove', { name: currentSel.name })" class="mt-1" @run="forget()" />
						<wf-result class="mt-1" :action="forgetAct" :text="sayError(forgetAct, 'could_not_save')" @retry="forgetAct.retry()" />
					</div>
				</div>

				<!-- Paso 5: papel del medidor -->
				<div v-if="currentSel" class="step">
					<div class="step-num">3</div>
					<div class="step-body">
						<div class="step-title">{{ $t('plugins.WorkshopPower.meterConfig.how_it_is_connected_and_what') }}</div>
						<v-row dense>
							<v-col cols="12" sm="6">
								<wf-field id="mc-name" :label="$t('plugins.WorkshopPower.meterConfig.name')">
									<v-text-field id="mc-name" v-model.trim="aj.name" :aria-label="$t('plugins.WorkshopPower.meterConfig.name')" dense outlined hide-details />
								</wf-field>
							</v-col>
							<v-col cols="12" sm="6">
								<wf-field id="mc-connection" :label="$t('plugins.WorkshopPower.meterConfig.connection')">
									<v-select id="mc-connection" v-model="aj.inside_of" :items="optionsInside" :aria-label="$t('plugins.WorkshopPower.meterConfig.connection')" dense outlined hide-details />
								</wf-field>
							</v-col>
						</v-row>
						<div class="text-caption grey--text mt-1">
							{{ $t('plugins.WorkshopPower.meterConfig.own_line_its_consumption_adds_to') }}
						</div>
						<v-checkbox v-model="aj.feeds_pi" dense hide-details :label="$t('plugins.WorkshopPower.meterConfig.powers_the_system_cutting_it_shuts')" />
						<v-checkbox v-model="aj.short" dense hide-details :label="$t('plugins.WorkshopPower.meterConfig.cut_on_shutdown_shut_down_when')" />
						<wf-field v-if="aj.short && !aj.feeds_pi" id="mc-order" class="mt-2 narrow-field" :label="$t('plugins.WorkshopPower.meterConfig.order')">
							<v-text-field id="mc-order" v-model.number="aj.order" type="number" :aria-label="$t('plugins.WorkshopPower.meterConfig.order')" dense outlined hide-details />
						</wf-field>
						<div class="text-caption grey--text">{{ $t('plugins.WorkshopPower.meterConfig.the_ones_that_don_t_power') }}</div>
						<v-row dense class="mt-2">
							<v-col cols="12" sm="6">
								<wf-field id="mc-watch" :label="$t('plugins.WorkshopPower.meterConfig.watch_a_heater')">
									<v-select id="mc-watch" v-model="aj.watchesCal" :items="optionsWatches" :aria-label="$t('plugins.WorkshopPower.meterConfig.watch_a_heater')" dense outlined hide-details />
								</wf-field>
							</v-col>
							<v-col v-if="aj.watchesCal" cols="12" sm="6">
								<wf-field id="mc-threshold" :label="$t('plugins.WorkshopPower.meterConfig.alert_above_w')">
									<v-text-field id="mc-threshold" v-model.number="aj.threshold" type="number" :aria-label="$t('plugins.WorkshopPower.meterConfig.alert_above_w')" dense outlined hide-details />
								</wf-field>
							</v-col>
						</v-row>
						<v-checkbox v-if="aj.watchesCal" v-model="aj.cutSiAlarm" dense hide-details :label="$t('plugins.WorkshopPower.meterConfig.and_cut_this_meter')" />
						<div class="text-caption grey--text">
							{{ $t('plugins.WorkshopPower.meterConfig.safety_alarm_if_this_meter_draws') }}
						</div>
						<wf-action-button :action="settingsAct" class="mt-2" :label="$t('plugins.WorkshopPower.meterConfig.save_settings')" @run="saveSettings()" />
						<wf-result class="mt-1" :action="settingsAct" :text="sayError(settingsAct, 'not_saved')" @retry="settingsAct.retry()" />
					</div>
				</div>
						</div>
					</v-card>
				</div>
			</v-expand-transition>
		</div>
		<div v-if="orderCut.length" class="text-caption mt-2">
			<v-icon small class="mr-1" aria-hidden="true">mdi-power</v-icon>{{ $t('plugins.WorkshopPower.meterConfig.on_shutdown_it_cuts') }} <b>{{ orderCut.join(' → ') }}</b>
			<span class="grey--text">{{ $t('plugins.WorkshopPower.meterConfig.the_one_powering_the_system_always') }}</span>
		</div>

		<meter-health v-if="meter && !open" />
	</div>
</template>

<script>
import i18n from '../../i18n'

'use strict'

import { mapActions } from 'vuex'
import { api } from './workshop-api.js'
import { roleMixin } from './role-mixin.js' // vue/_shared
import { signedOut } from './workshop-auth.js' // vue/_shared
import { isRefusal, refusalNow } from './session-refusal.js' // a refusal told by its cause: isRefusal, refusalNow, refusalCauseNow
import { pluginOf } from './workshop-ids.js' // Id nuevo o viejo del plugin
import { dataOf } from './plugin-data.js'
import MeterCard from './MeterCard.vue'
import MeterHealth from './MeterHealth.vue'
import HelpFold from './HelpFold.vue' // vue/_shared36
import TuyaAccounts from './TuyaAccounts.vue'
import WfField from './WfField.vue' // vue/_shared36
import ErrorNotice from './ErrorNotice.vue' // vue/_shared36
import WfActionButton from './WfActionButton.vue' // vue/_shared36 (FASE2)
import WfResult from './WfResult.vue' // vue/_shared36 (FASE2)
import { createAction } from './workshop-action.js' // vue/_shared36 (FASE2)

export default {
	components: { HelpFold, ErrorNotice, TuyaAccounts, WfField, MeterCard, MeterHealth, WfActionButton, WfResult },
	mixins: [roleMixin],
	// the meter data (its local key too) of the previous person stays in no field: it is read again (onSessionChange)
	sessionData: ['meter', 'meters', 'orderCut', 'sel', 'newName', 'aj', 'queried', 'queryError', 'form', 'viewKey', 'found', 'searchError', 'testResult', 'testedWith', 'open', 'accounts', 'listed', 'cloudError', 'cloudErrors', 'searched'],
	sessionErrors: ['queryError', 'searchError', 'cloudError'], // what a refusal or a failure said: cleared when the person signs in, out or changes role (role-mixin.js)
	props: {
		live: { type: Boolean, default: false },
		openEditor: { type: Boolean, default: false }
	},
	data() {
		return {
			meter: null,
			meters: [],
			orderCut: [],
			sel: null, // key of the meter being edited
			newName: null,
			aj: { name: '', inside_of: null, feeds_pi: false, short: true, order: 0, watchesCal: null, threshold: 40, cutSiAlarm: false },
			// the three writes of the editor (workshop-action.js): sending, done / refused, one request at a time
			saveAct: createAction({ run: () => this.doSave() }),
			settingsAct: createAction({ run: () => this.doSaveSettings() }),
			forgetAct: createAction({ run: () => this.doForget(), arm: 'double' }),
			// the Tuya cloud accounts (never a secret), the devices they listed (never a key) and what the last search said
			accounts: [],
			listed: null,
			cloudError: null,
			cloudErrors: [],
			searched: '',
			querying: false,
			queryError: null, // the error of the last read of the meters (a refusal too): the page says its cause
			queried: false,
			open: this.openEditor,
			versions: ['3.1', '3.2', '3.3', '3.4', '3.5'],
			form: { id: '', ip: '', key: '', version: '3.3' },
			viewKey: false,
			searching: false,
			found: null,
			searchError: null,
			testing: false,
			testResult: null,
			testedWith: null
		};
	},
	computed: {
		signedOutNow() {
			void this.identityTick;
			return signedOut();
		},
		currentSel() {
			return this.meters.find(m => m.key === this.sel) || null;
		},
		// the editor is for a meter that does not exist yet (Add) or for one of the cards (Edit)
		isNew() {
			return !this.currentSel;
		},
		// the cards have order 0, 2, 4...; the editor goes right after the card being edited, or at the end for a new meter
		editorOrder() {
			const i = this.meters.findIndex(m => m.key === this.sel);
			return i >= 0 ? i * 2 + 1 : this.meters.length * 2 + 1;
		},
		optionsInside() {
			return [{ text: i18n.t('plugins.WorkshopPower.meterConfig.own_line_adds_to_the_total'), value: null }].concat(this.meters.filter(m => m.key !== this.sel).map(m => ({ text: i18n.t('plugins.WorkshopPower.meterConfig.inside_not_added', { name: m.name }), value: m.key })));
		},
		optionsWatches() {
			const hs = ((this.$store.state.machine.model.heat || {}).heaters || []).map((h, i) => h ? { text: i18n.t('plugins.WorkshopPower.meterConfig.heater_n', { n: i }), value: 'H' + i } : null).filter(Boolean);
			return [{ text: i18n.t('plugins.WorkshopPower.meterConfig.none'), value: null }, { text: i18n.t('plugins.WorkshopPower.meterConfig.heated_bed'), value: 'bed' }, { text: i18n.t('plugins.WorkshopPower.meterConfig.heated_chamber'), value: 'camera' }].concat(hs);
		},
		sameId() {
			const m = this.currentSel;
			return !!(m && this.form.id && this.form.id === m.id);
		},
		canTest() {
			return !!(this.form.id && this.form.ip && (this.form.key || this.sameId || this.fromCloud));
		},
		// the service has the key of this device (an account listed it): nothing has to be typed
		fromCloud() {
			return !!(this.listed && this.listed.some(d => d.id === this.form.id));
		},
		pairedAgain() {
			return !!(this.currentSel && this.listed && this.listed.some(d => d.id === this.form.id && d.key_changed));
		},
		// editing a card with ANOTHER device in the form: it will replace the device of that meter
		replaces() {
			return !!(this.currentSel && this.form.id && this.form.id !== this.currentSel.id);
		},
		// the devices of the account with the address the network search saw, then what only the network search found
		rows() {
			const lan = this.found || [];
			const out = (this.listed || []).map(d => {
				const seen = lan.find(x => x.id === d.id);
				return { id: d.id, name: d.name, account: d.account, ip: seen ? seen.ip : '', version: seen ? seen.version : '', keyChanged: !!d.key_changed };
			});
			return out.concat(lan.filter(x => !out.some(d => d.id === x.id)).map(x => ({ id: x.id, name: '', account: '', ip: x.ip, version: x.version, keyChanged: false })));
		},
		signature() {
			return JSON.stringify(this.form);
		},
		// "Save" only with a successful test of EXACTLY this data
		testOk() {
			return !!(this.testResult && this.testResult.ok && this.testedWith === this.signature);
		}
	},
	watch: {
		// the person signed in after the page opened: ask again, the first answer was a refusal
		signedOutNow(out) {
			if (!out && !this.queried) {
				this.query();
			}
		},
		openEditor(v) {
			if (v) {
				this.open = true;
			}
		}
	},
	mounted() {
		this.query();
	},
	beforeDestroy() {
		this.resetActs();
	},
	methods: {
		applyState(r) {
			this.meter = r.meter || null;
			this.meters = r.meters || [];
			this.orderCut = r.order_cut || [];
			if (r.accounts) this.accounts = r.accounts;
		},
		nameOf(key) {
			const m = this.meters.find(x => x.key === key);
			return m ? m.name : key;
		},
		// live state of a card: { state: 'ok' | 'bad' | 'none', text }
		readingOf(m) {
			const pl = pluginOf(this.$store.state.machine.model.plugins, 'service');
			const ca = dataOf(pl, 'consumptionCurrent');
			const x = ca && (ca.meters || []).find(y => y.key === m.key);
			if (!x) return { state: 'none', text: '--' };
			return x.ok ? { state: 'ok', text: Math.round(x.power_w) + ' W' } : { state: 'bad', text: i18n.t('plugins.WorkshopPower.common.no_reading') };
		},
		edit(m) {
			this.sel = m.key;
			this.newName = null;
			this.form = { id: m.id, ip: m.ip, key: '', version: m.version || '3.3' };
			this.testResult = null;
			this.resetActs();
			this.loadSettings();
						this.open = true;
		},
		// what meter.cloud answered (a search, or an account just added)
		onListed(r) {
			this.applyState(r);
			this.listed = r.devices || [];
			this.cloudErrors = r.errors || [];
			this.cloudError = null;
		},
		onAccountRemoved(r) {
			this.applyState(r);
			this.listed = null;
			this.cloudErrors = [];
			this.searched = '';
		},
		async searchAccounts() {
			if (!this.accounts.length) return;
			try {
				const r = await this.m9003('cloud');
				if (r.ok) {
					this.onListed(r);
				} else {
					this.listed = null;
					this.cloudError = r.error;
				}
			} catch (e) {
				this.cloudError = isRefusal(e) ? refusalNow(e, 'technician') : i18n.t('plugins.WorkshopPower.meterConfig.no_response') + (e.message || e);
			}
		},
		// closes the editor and forgets what was typed (the list of meters stays as it was)
		closeEditor() {
			this.open = false;
			this.sel = null;
			this.newName = null;
			this.form = { id: '', ip: '', key: '', version: '3.3' };
			this.testResult = null;
			this.resetActs();
			this.$emit('closed');
		},
		newMeter() {
			let n = this.meters.length + 1;
			while (this.meters.some(m => m.key === 'm' + n)) n++;
			this.sel = this.meters.length ? 'm' + n : 'general';
			this.newName = this.meters.length ? i18n.t('plugins.WorkshopPower.meterConfig.meter_n', { n }) : i18n.t('plugins.WorkshopPower.meterConfig.general_name');
			this.form = { id: '', ip: '', key: '', version: '3.3' };
			this.testResult = null;
			this.resetActs();
						this.open = true;
			this.$nextTick(() => { const e = this.$el.querySelector('.editor'); if (e && e.scrollIntoView) e.scrollIntoView({ block: 'nearest', behavior: 'smooth' }); });
		},
		loadSettings() {
			const m = this.currentSel;
			if (!m) return;
			this.aj = {
				name: m.name, inside_of: m.inside_of, feeds_pi: m.feeds_pi, short: m.short, order: m.order,
				watchesCal: m.watches ? m.watches.heater : null, threshold: m.watches ? m.watches.threshold_w : 40, cutSiAlarm: m.watches ? !!m.watches.cut : false
			};
		},
		saveSettings() {
			this.settingsAct.run({});
		},
		async doSaveSettings() {
			const a = this.aj;
			const cambios = {
				name: a.name || this.sel, inside_of: a.inside_of || null, feeds_pi: !!a.feeds_pi, short: !!a.short, order: Number(a.order) || 0,
				watches: a.watchesCal ? { heater: a.watchesCal, threshold_w: Number(a.threshold) || 40, cut: !!a.cutSiAlarm } : null
			};
			const r = await this.m9003('settings', { meter: String(this.sel || ''), changes: cambios });
			if (r.ok === false) throw new Error(r.error || 'error');
			this.applyState(r);
			this.loadSettings();
			this.$emit('changed');
			return { text: i18n.t('plugins.WorkshopPower.meterConfig.saved') };
		},
		// the sentence of a refused write: its cause when it is a refusal (no session / role), else the failure with its prefix
		sayError(act, key) {
			const e = act.state === 'error' ? act.error : null;
			if (!e) return '';
			return isRefusal(e) ? refusalNow(e, 'technician') : i18n.t('plugins.WorkshopPower.meterConfig.' + key) + (e.message || e);
		},
		resetActs() {
			this.saveAct.reset();
			this.settingsAct.reset();
			this.forgetAct.reset();
		},
		...mapActions('machine', ['sendCode']),
		// API of WorkshopService: meter.<op> -> the JSON of the service
		async m9003(op, args) {
			return await api('meter.' + op, args || {});
		},
		params() {
			const f = this.form;
			const nombre = this.currentSel ? this.currentSel.name : this.newName || this.sel || '';
			// the local key goes as plain text (the API takes any character)
			return { meter: String(this.sel || ''), name: String(nombre), id: String(f.id || ''), ip: String(f.ip || ''), key: String(f.key || ''), version: String(f.version || '') };
		},
		// the person signed in / out or the role changed: the meter is read again
		onSessionChange() {
			this.resetActs(); // what was in the air belonged to the person who left
			this.query();
		},
		async query() {
			this.querying = true;
			try {
				const r = await this.m9003('get');
				this.applyState(r);
				this.queryError = null;
				this.queried = true;
				if (!this.meters.length) {
					this.newMeter();
				}
			} catch (e) {
				this.meter = null;
				this.queryError = e;
			} finally {
				this.querying = false;
			}
		},
		async search() {
			this.searching = true;
			this.searchError = null;
			this.cloudError = null;
			this.cloudErrors = [];
			this.searched = '';
			try {
				await this.searchAccounts(); // one after the other: two slow calls at once may be refused
				const r = await this.m9003('search');
				if (r.ok) {
					this.found = r.devices || [];
					this.searched = i18n.t('plugins.WorkshopPower.meterConfig.search_summary', { network: this.found.length, accounts: this.listed ? this.listed.length : 0 });
				} else {
					this.searchError = r.error;
				}
			} catch (e) {
				this.searchError = isRefusal(e) ? refusalNow(e, 'technician') : i18n.t('plugins.WorkshopPower.meterConfig.the_search_didn_t_respond') + (e.message || e);
			} finally {
				this.searching = false;
			}
		},
		// a found device that is already one of the configured meters (same ID)
		configuredOf(d) {
			return this.meters.find(m => m.id === d.id) || null;
		},
		// a configured one opens its own card (with the IP the search saw); another one fills the editor
		pickFound(d) {
			const m = this.configuredOf(d);
			if (!m) {
				this.use(d);
				if (this.isNew && d.name) this.newName = d.name;
				return;
			}
			if (!this.currentSel || this.currentSel.key !== m.key) this.edit(m);
			this.use(d);
		},
		use(d) {
			if (d.id !== this.form.id) {
				this.form.key = '';
			}
			this.form.id = d.id;
			if (d.ip) this.form.ip = d.ip;
			if (this.versions.includes(d.version)) {
				this.form.version = d.version;
			}
			this.testResult = null;
		},
		async test() {
			this.testing = true;
			this.saveAct.reset();
			const signature = this.signature;
			try {
				// meter.test takes no name (only meter.save does)
				const { name, ...testArgs } = this.params();
				this.testResult = await this.m9003('test', testArgs);
				this.testedWith = signature;
			} catch (e) {
				this.testResult = { ok: false, error: isRefusal(e) ? refusalNow(e, 'technician') : i18n.t('plugins.WorkshopPower.meterConfig.no_response') + (e.message || e) };
			} finally {
				this.testing = false;
			}
		},
		save() {
			this.saveAct.run({});
		},
		async doSave() {
			const r = await this.m9003('save', this.params());
			if (!r.ok) throw new Error(r.error || 'error');
			this.testResult = r;
			this.applyState(r);
			this.newName = null;
			this.form.key = '';
			this.testedWith = this.signature;
			if (this.listed) {
				// the saved meter now has the key of the account
				this.listed = this.listed.map(d => d.id === this.form.id ? Object.assign({}, d, { key_changed: false }) : d);
			}
			this.loadSettings();
			this.$emit('changed');
			return { text: i18n.t('plugins.WorkshopPower.meterConfig.saved_live_readings_use_this_meter') };
		},
		forget() {
			this.forgetAct.run({});
		},
		async doForget() {
			const r = await this.m9003('forget', { meter: String(this.sel || '') });
			this.applyState(r);
			this.testResult = null;
			this.sel = null;
			this.open = false;
			this.$emit('changed');
		}
	}
};
</script>

<style scoped>
.meter-current {
	display: flex;
	align-items: center;
	flex-wrap: wrap;
	gap: 8px;
	margin-bottom: 12px;
}
.mlist {
	display: flex;
	flex-direction: column;
	gap: 12px;
}
.meter-data {
	overflow-wrap: anywhere;
}
/* the editor is a block of its own: more air above it, a labelled divider for a new meter, an accent border and a tinted header */
.editor-wrap {
	margin-top: 8px;
}
.editor-divider {
	display: flex;
	align-items: center;
	gap: 12px;
	margin: 16px 0 12px;
	font-size: 12px;
	font-weight: 600;
	text-transform: uppercase;
	letter-spacing: 0.04em;
	color: var(--tp-faint, #9e9e9e);
}
.editor-divider::before,
.editor-divider::after {
	content: '';
	flex: 1 1 0;
	height: 1px;
	background: rgba(128, 128, 128, 0.4);
}
.editor {
	border-radius: 10px;
	overflow: hidden;
}
/* the editor is a plain card of the family (its border and its accent line come from design/family.css; the "new meter" divider above names it) */
.editor-head {
	display: flex;
	align-items: center;
	gap: 10px;
	padding: 12px 14px;
	background: transparent;
	border-bottom: 1px solid rgba(128, 128, 128, 0.25);
}
.editor-titles {
	flex: 1 1 auto;
	min-width: 0;
}
.editor-title {
	display: flex;
	align-items: center;
	flex-wrap: wrap;
	gap: 4px 8px;
}
.editor-body {
	padding: 8px 14px 14px;
}
.actions {
	display: flex;
	align-items: center;
	flex-wrap: wrap;
	gap: 8px;
	margin-top: 12px;
	padding-top: 12px;
	border-top: 1px solid rgba(128, 128, 128, 0.25);
}
.step {
	display: flex;
	gap: 12px;
	padding: 12px 0;
	border-top: 1px solid rgba(128, 128, 128, 0.18);
}
.step-num {
	flex: 0 0 26px;
	height: 26px;
	border-radius: 50%;
	background: #1976d2;
	color: #fff;
	font-weight: 600;
	font-size: 14px;
	display: flex;
	align-items: center;
	justify-content: center;
}
.step-body {
	flex: 1 1 auto;
	min-width: 0;
}
.step-title {
	font-weight: 500;
	margin-bottom: 4px;
}
.steps-list {
	padding-left: 18px;
	margin: 4px 0;
}
.steps-list li {
	margin-bottom: 4px;
}
.narrow-field {
	max-width: 140px;
}
.encontrado {
	display: flex;
	align-items: center;
	flex-wrap: wrap;
	padding: 8px 10px;
	border-radius: 6px;
	cursor: pointer;
	border: 1px solid rgba(128, 128, 128, 0.25);
	margin-bottom: 6px;
}
.encontrado:hover {
	background: rgba(128, 128, 128, 0.1);
}
.found-sel {
	border-color: #2196f3;
	background: rgba(33, 150, 243, 0.12);
}
.result {
	padding: 8px 12px;
	border-radius: 6px;
	font-size: 13px;
}
.result-ok {
	background: rgba(102, 187, 106, 0.14);
}
.result-error {
	background: rgba(239, 83, 80, 0.14);
}
@media (max-width: 480px) {
	.editor-head,
	.editor-body {
		padding-left: 10px;
		padding-right: 10px;
	}
	.actions .v-btn {
		flex: 1 1 auto;
	}
}
</style>
