<script setup>
import { ref } from 'vue'
import Checkbox from "../../../Checkbox.vue";

const props = defineProps({
  platform: String,
  config: Object,
})

const config = ref(props.config)
</script>

<template>
  <div id="intel-quicksync-encoder" class="config-page">
    <!-- QuickSync Preset -->
    <div class="mb-3">
      <label for="qsv_preset" class="form-label">{{ $t('config.qsv_preset') }}</label>
      <select id="qsv_preset" class="form-select" v-model="config.qsv_preset">
        <option value="veryfast">{{ $t('config.qsv_preset_veryfast') }}</option>
        <option value="faster">{{ $t('config.qsv_preset_faster') }}</option>
        <option value="fast">{{ $t('config.qsv_preset_fast') }}</option>
        <option value="medium">{{ $t('config.qsv_preset_medium') }}</option>
        <option value="slow">{{ $t('config.qsv_preset_slow') }}</option>
        <option value="slower">{{ $t('config.qsv_preset_slower') }}</option>
        <option value="slowest">{{ $t('config.qsv_preset_slowest') }}</option>
      </select>
    </div>

    <!-- QuickSync Coder (H264) -->
    <div class="mb-3">
      <label for="qsv_coder" class="form-label">{{ $t('config.qsv_coder') }}</label>
      <select id="qsv_coder" class="form-select" v-model="config.qsv_coder">
        <option value="auto">{{ $t('config.ffmpeg_auto') }}</option>
        <option value="cabac">{{ $t('config.coder_cabac') }}</option>
        <option value="cavlc">{{ $t('config.coder_cavlc') }}</option>
      </select>
    </div>

    <!-- Allow Slow HEVC Encoding -->
    <Checkbox class="mb-3"
              id="qsv_slow_hevc"
              locale-prefix="config"
              v-model="config.qsv_slow_hevc"
              default="false"
    ></Checkbox>

    <!-- Media Foundation Rate Control -->
    <div class="mb-3">
      <label for="mf_rate_control" class="form-label">{{ $t('config.mf_rate_control') }}</label>
      <select id="mf_rate_control" class="form-select" v-model="config.mf_rate_control">
        <option value="default">default</option>
        <option value="cbr">cbr</option>
        <option value="pc_vbr">pc_vbr</option>
        <option value="u_vbr">u_vbr</option>
        <option value="quality">quality</option>
        <option value="ld_vbr">ld_vbr</option>
        <option value="g_vbr">g_vbr</option>
        <option value="gld_vbr">gld_vbr</option>
      </select>
      <div class="form-text">{{ $t('config.mf_rate_control_desc') }}</div>
    </div>

    <!-- Media Foundation Scenario -->
    <div class="mb-3">
      <label for="mf_scenario" class="form-label">{{ $t('config.mf_scenario') }}</label>
      <select id="mf_scenario" class="form-select" v-model="config.mf_scenario">
        <option value="default">default</option>
        <option value="display_remoting">display_remoting</option>
        <option value="video_conference">video_conference</option>
        <option value="archive">archive</option>
        <option value="live_streaming">live_streaming</option>
        <option value="camera_record">camera_record</option>
        <option value="display_remoting_with_feature_map">display_remoting_with_feature_map</option>
      </select>
      <div class="form-text">{{ $t('config.mf_scenario_desc') }}</div>
    </div>

    <!-- Media Foundation Low Latency Mode -->
    <Checkbox class="mb-3"
              id="mf_low_latency"
              locale-prefix="config"
              v-model="config.mf_low_latency"
              default="true"
    ></Checkbox>

    <!-- Media Foundation Keyframe Interval -->
    <div class="mb-3">
      <label for="mf_gop_size" class="form-label">{{ $t('config.mf_gop_size') }}</label>
      <input type="number" min="1" max="600" class="form-control" id="mf_gop_size" placeholder="120" v-model="config.mf_gop_size" />
      <div class="form-text">{{ $t('config.mf_gop_size_desc') }}</div>
    </div>

    <!-- Media Foundation H.264 Profile -->
    <div class="mb-3">
      <label for="mf_h264_profile" class="form-label">{{ $t('config.mf_h264_profile') }}</label>
      <select id="mf_h264_profile" class="form-select" v-model="config.mf_h264_profile">
        <option value="high">high</option>
        <option value="main">main</option>
        <option value="baseline">baseline</option>
      </select>
      <div class="form-text">{{ $t('config.mf_h264_profile_desc') }}</div>
    </div>
  </div>
</template>
