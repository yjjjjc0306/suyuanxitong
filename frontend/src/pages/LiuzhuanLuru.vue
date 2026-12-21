<template>
  <section class="sy-yemian">
    <header class="sy-yemiantoubu sy-jianju-xia">
      <div>
        <h1 class="sy-yemianbiaoti">跨境流转与存证</h1>
        <p class="sy-fubiaoti">商品建档 → 单证存证 → 角色签名上链，全流程 Ed25519 数字签名保护</p>
      </div>
    </header>

    <div class="liuru-lange">
      <!-- 第一步：商品建档 -->
      <div class="sy-kapian sy-jianju-xia">
        <div class="sy-mokuaitoubu">
          <div class="sy-mokuaibiaoti">① 跨境商品批次建档</div>
          <el-button
            v-if="shangpinLiebiao.length > 0"
            size="small"
            text
            @click="chushiHuaShangpinBiaodan"
          >
            清空
          </el-button>
        </div>
        <el-form
          ref="shangpinFormRef"
          :model="shangpinBiaodan"
          :rules="shangpinGuize"
          label-width="110px"
          class="shangpin-biaodan sy-jianju-shang"
          @submit.prevent="tijiaoShangpin"
        >
          <el-row :gutter="18">
            <el-col :xs="24" :sm="12">
              <el-form-item label="商品编码" prop="shangpinBianma">
                <el-input v-model="shangpinBiaodan.shangpinBianma" placeholder="例如 AU-BEEF-2026-11" maxlength="40" />
              </el-form-item>
            </el-col>
            <el-col :xs="24" :sm="12">
              <el-form-item label="商品名称" prop="shangpinMingcheng">
                <el-input v-model="shangpinBiaodan.shangpinMingcheng" placeholder="例如 澳洲谷饲西冷牛排" maxlength="40" />
              </el-form-item>
            </el-col>
          </el-row>
          <el-row :gutter="18">
            <el-col :xs="24" :sm="8">
              <el-form-item label="产国">
                <el-input v-model="shangpinBiaodan.yuanchandi" placeholder="澳大利亚" />
              </el-form-item>
            </el-col>
            <el-col :xs="24" :sm="8">
              <el-form-item label="规格">
                <el-input v-model="shangpinBiaodan.guige" placeholder="标准包装" />
              </el-form-item>
            </el-col>
            <el-col :xs="24" :sm="8">
              <el-form-item label="批次号">
                <el-input v-model="shangpinBiaodan.piciHao" placeholder="BATCH-xxx" />
              </el-form-item>
            </el-col>
          </el-row>
          <el-row :gutter="18">
            <el-col :xs="24" :sm="24">
              <el-form-item label="溯源码">
                <el-input
                  v-model="shangpinBiaodan.suyuanMa"
                  placeholder="留空由系统自动生成 (FTP-年份-序号)"
                  clearable
                >
                  <template #append>
                    <el-button link @click="shengchengSuyuanMa">生成一个</el-button>
                  </template>
                </el-input>
              </el-form-item>
            </el-col>
          </el-row>
          <el-form-item style="margin-top: 4px">
            <el-button type="primary" :loading="shangpinTijiaoZhong" @click="tijiaoShangpin">
              登记商品档案
            </el-button>
            <span class="suyuan-tishi sy-dengkuan">
              当前选中溯源码：
              <strong>{{ dangxianSuyuanMa || '（请先建档或手动生成）' }}</strong>
            </span>
          </el-form-item>
        </el-form>
      </div>

      <!-- 第二步：单证存证上传 -->
      <div class="sy-kapian sy-jianju-xia">
        <div class="sy-mokuaitoubu">
          <div class="sy-mokuaibiaoti">② 电子单证存证（可选，≤ 10 MB）</div>
          <span class="sy-cizi sy-xiaoxiao">自动计算 SHA-256 指纹供上链</span>
        </div>
        <el-upload
          class="sy-jianju-shang"
          :auto-upload="false"
          :show-file-list="true"
          :limit="1"
          :file-list="danzhengWenjianLie"
          :on-change="chuliDanzhengXuanze"
          :on-remove="qingkongDanzheng"
          accept=".pdf,.doc,.docx,.jpg,.jpeg,.png,.txt,.xls,.xlsx"
          drag
        >
          <el-icon class="el-icon--upload upload-icon"><UploadFilled /></el-icon>
          <div class="el-upload__text">拖拽单证文件到此处，或 <em>点击选择</em></div>
          <template #tip>
            <div class="el-upload__tip">支持 PDF / Office / 图片 / 文本，单个文件不超过 10 MB</div>
          </template>
        </el-upload>
        <div v-if="yiShangchuanDanzheng" class="danzheng-zhuangtai sy-jianju-shang">
          <el-alert
            type="success"
            :closable="false"
            show-icon
            :title="`存证成功 · ${yiShangchuanDanzheng.danzhengMingcheng}`"
          >
            <template #default>
              <div class="danzheng-xiangqing">
                <div><strong>单证编号：</strong><span class="sy-dengkuan">{{ yiShangchuanDanzheng.danzhengBianhao }}</span></div>
                <div><strong>SHA-256：</strong><span class="sy-dengkuan">{{ yiShangchuanDanzheng.danzhengHash }}</span></div>
                <div><strong>大小：</strong>{{ syGeshihuaWenjianDaxiao(yiShangchuanDanzheng.wenjianDaxiao) }}</div>
              </div>
            </template>
          </el-alert>
        </div>
      </div>

      <!-- 第三步：流转事件签名上链 -->
      <div class="sy-kapian sy-kapian-man">
        <div class="sy-mokuaitoubu">
          <div class="sy-mokuaibiaoti">③ 角色流转事件 · Ed25519 签名上链</div>
          <span class="sy-cizi sy-xiaoxiao">由后端自动选择对应节点 /mineBlock 出块并广播全网</span>
        </div>
        <el-form
          ref="liuzhuanFormRef"
          :model="liuzhuanBiaodan"
          :rules="liuzhuanGuize"
          label-width="120px"
          class="sy-jianju-shang"
          @submit.prevent="tijiaoLiuzhuan"
        >
          <el-row :gutter="18">
            <el-col :xs="24" :sm="8">
              <el-form-item label="操作角色" prop="caozuoJuese">
                <el-select
                  v-model="liuzhuanBiaodan.caozuoJuese"
                  placeholder="选择角色"
                  style="width: 100%"
                >
                  <el-option
                    v-for="juese in jueseXuanxiangLiebiao"
                    :key="juese.juese"
                    :label="`${juese.mingcheng}（${juese.juese}）`"
                    :value="juese.juese"
                  />
                </el-select>
              </el-form-item>
            </el-col>
            <el-col :xs="24" :sm="16">
              <el-form-item label="流转环节" prop="huanjie">
                <el-select
                  v-model="liuzhuanBiaodan.huanjie"
                  placeholder="先选角色"
                  style="width: 100%"
                  :disabled="!dangqianJuesePeizhi"
                >
                  <el-option
                    v-for="huanjie in dangqianJieshouHuanjie"
                    :key="huanjie.biaoshi"
                    :label="huanjie.mingcheng"
                    :value="huanjie.biaoshi"
                  />
                </el-select>
              </el-form-item>
            </el-col>
          </el-row>
          <el-row :gutter="18">
            <el-col :xs="24" :sm="12">
              <el-form-item label="溯源码" prop="suyuanMa">
                <el-input v-model="liuzhuanBiaodan.suyuanMa" placeholder="留空使用当前商品建档的溯源码" />
              </el-form-item>
            </el-col>
            <el-col :xs="24" :sm="12">
              <el-form-item label="发生地点" prop="didian">
                <el-input
                  v-model="liuzhuanBiaodan.didian"
                  :placeholder="dangqianJuesePeizhi?.morenDidian || '请输入发生地点'"
                />
              </el-form-item>
            </el-col>
          </el-row>
          <el-form-item label="备注说明">
            <el-input
              v-model="liuzhuanBiaodan.beizhu"
              type="textarea"
              :rows="3"
              maxlength="200"
              show-word-limit
              placeholder="可选：填写本次流转的补充说明"
            />
          </el-form-item>
          <el-form-item>
            <el-button type="primary" :loading="liuzhuanTijiaoZhong" @click="tijiaoLiuzhuan">
              提交签名上链
            </el-button>
            <el-tag v-if="yiShangchuanDanzheng" type="info" effect="plain" style="margin-left: 12px">
              将携带单证指纹 {{ syDuanHaxi(yiShangchuanDanzheng.danzhengHash) }}
            </el-tag>
          </el-form-item>
        </el-form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue';
import { ElMessage } from 'element-plus';
import { UploadFilled } from '@element-plus/icons-vue';
import { huoquShangpinLiebiao, chuangjianShangpinDangan } from '../api/shangpinApi.js';
import { shangchuanDanzhengWenjian } from '../api/danzhengApi.js';
import { tijiaoSuyuanShijian } from '../api/suyuanApi.js';
import { jueseXuanxiangLiebiao } from '../peizhi/jueseZidian.js';
import { syDuanHaxi, syGeshihuaWenjianDaxiao } from '../gongju/syGeshihua.js';

// ========== 商品建档 ==========
const shangpinFormRef = ref(null);
const shangpinBiaodan = reactive({
  shangpinBianma: '',
  shangpinMingcheng: '',
  yuanchandi: '',
  guige: '',
  piciHao: '',
  suyuanMa: '',
});
const shangpinGuize = {
  shangpinBianma: [{ required: true, message: '请输入商品编码', trigger: 'blur' }],
  shangpinMingcheng: [{ required: true, message: '请输入商品名称', trigger: 'blur' }],
};
const shangpinTijiaoZhong = ref(false);
const shangpinLiebiao = ref([]);
const dangxianSuyuanMa = ref('');

function chushiHuaShangpinBiaodan() {
  Object.assign(shangpinBiaodan, {
    shangpinBianma: '',
    shangpinMingcheng: '',
    yuanchandi: '',
    guige: '',
    piciHao: '',
    suyuanMa: '',
  });
  shangpinFormRef.value?.resetFields();
}

async function shengchengSuyuanMa() {
  const shijian = new Date();
  const nianfen = shijian.getFullYear();
  const xuhao = String(shijian.getMonth() * 100 + shijian.getDate()).padStart(4, '0');
  shangpinBiaodan.suyuanMa = `FTP-${nianfen}-${xuhao}${Math.floor(Math.random() * 10)}`;
}

async function tijiaoShangpin() {
  const v = await shangpinFormRef.value?.validate().catch(() => null);
  if (!v) return;

  shangpinTijiaoZhong.value = true;
  try {
    const jieguo = await chuangjianShangpinDangan({ ...shangpinBiaodan });
    dangxianSuyuanMa.value = jieguo.shuju.suyuanMa;
    // 回填到流转表单
    liuzhuanBiaodan.suyuanMa = jieguo.shuju.suyuanMa;
    ElMessage.success(`建档成功，溯源码 ${dangxianSuyuanMa.value}`);
    await zaihuoShangpin();
    chushiHuaShangpinBiaodan();
  } catch (err) {
    ElMessage.error(err.message || '商品建档失败');
  } finally {
    shangpinTijiaoZhong.value = false;
  }
}

async function zaihuoShangpin() {
  try {
    const jieguo = await huoquShangpinLiebiao();
    shangpinLiebiao.value = jieguo.shuju || [];
  } catch (err) {
    console.log('----------', '加载商品列表失败：', err.message);
  }
}

// ========== 单证存证 ==========
const danzhengWenjianLie = ref([]);
const zaiShangchuanDanzheng = ref(false);
const yiShangchuanDanzheng = ref(null);

function chuliDanzhengXuanze(file) {
  if (!file?.raw) return;
  zaiShangchuanDanzheng.value = true;
  shangchuanDanzhengWenjian(file.raw)
    .then((jieguo) => {
      yiShangchuanDanzheng.value = jieguo.shuju;
      ElMessage.success('单证存证成功，已生成 SHA-256 指纹');
    })
    .catch((err) => {
      danzhengWenjianLie.value = [];
      ElMessage.error(err.message || '单证上传失败');
    })
    .finally(() => {
      zaiShangchuanDanzheng.value = false;
    });
}

function qingkongDanzheng() {
  yiShangchuanDanzheng.value = null;
}

// ========== 流转上链 ==========
const liuzhuanFormRef = ref(null);
const liuzhuanBiaodan = reactive({
  suyuanMa: '',
  caozuoJuese: '',
  huanjie: '',
  didian: '',
  beizhu: '',
});
const liuzhuanGuize = {
  suyuanMa: [
    {
      validator: (_, value, cb) => {
        if (dangxianSuyuanMa.value && !value) {
          liuzhuanBiaodan.suyuanMa = dangxianSuyuanMa.value;
          cb();
          return;
        }
        if (!value) cb(new Error('请填写溯源码或先完成商品建档'));
        else cb();
      },
      trigger: 'blur',
    },
  ],
  caozuoJuese: [{ required: true, message: '请选择操作角色', trigger: 'change' }],
  huanjie: [{ required: true, message: '请选择流转环节', trigger: 'change' }],
  didian: [{ required: true, message: '请填写发生地点', trigger: 'blur' }],
};
const liuzhuanTijiaoZhong = ref(false);

const dangqianJuesePeizhi = computed(
  () => jueseXuanxiangLiebiao.find((j) => j.juese === liuzhuanBiaodan.caozuoJuese) || null
);

const dangqianJieshouHuanjie = computed(() => {
  if (!dangqianJuesePeizhi.value) return [];
  const biao = {
    chuchang_beian: '出厂备案',
    haiwai_fahuo: '海外离港发货',
    haiyun_yunshu: '国际海运运输',
    baoshui_ruku: '自贸港保税入库',
    wenkong_xunjian: '保税仓温控巡检',
    baoguan_heyan: '报关单证核验',
    haiguan_fangxing: '自贸港海关查验放行',
  };
  return dangqianJuesePeizhi.value.yunxuHuanjie.map((b) => ({
    biaoshi: b,
    mingcheng: biao[b] || b,
  }));
});

// 角色切换时若当前环节不在允许范围内，自动清空
watch(
  () => liuzhuanBiaodan.caozuoJuese,
  () => {
    if (!dangqianJieshouHuanjie.value.some((h) => h.biaoshi === liuzhuanBiaodan.huanjie)) {
      liuzhuanBiaodan.huanjie = '';
    }
    if (dangqianJuesePeizhi.value?.morenDidian && !liuzhuanBiaodan.didian) {
      liuzhuanBiaodan.didian = dangqianJuesePeizhi.value.morenDidian;
    }
  }
);

async function tijiaoLiuzhuan() {
  const v = await liuzhuanFormRef.value?.validate().catch(() => null);
  if (!v) return;

  liuzhuanTijiaoZhong.value = true;
  const suyuanMa = liuzhuanBiaodan.suyuanMa.trim() || dangxianSuyuanMa.value;

  const shuju = {
    suyuanMa,
    caozuoJuese: liuzhuanBiaodan.caozuoJuese,
    huanjie: liuzhuanBiaodan.huanjie,
    didian: liuzhuanBiaodan.didian.trim(),
    beizhu: liuzhuanBiaodan.beizhu.trim(),
  };

  if (yiShangchuanDanzheng.value) {
    shuju.danzhengMingcheng = yiShangchuanDanzheng.value.danzhengMingcheng;
    shuju.danzhengHash = yiShangchuanDanzheng.value.danzhengHash;
  }

  try {
    const jieguo = await tijiaoSuyuanShijian(shuju);
    ElMessage.success(`上链成功 · 区块 #${jieguo.qukuai?.index ?? '?'}`);
    // 重置流转表单（保留角色，方便连续录入）
    Object.assign(liuzhuanBiaodan, { huanjie: '', didian: '', beizhu: '' });
    liuzhuanFormRef.value?.clearValidate();
    // 单证清空调用，以免下一条事件误复用旧指纹
    qingkongDanzheng();
    danzhengWenjianLie.value = [];
  } catch (err) {
    ElMessage.error(err.message || '上链失败');
  } finally {
    liuzhuanTijiaoZhong.value = false;
  }
}

onMounted(() => {
  zaihuoShangpin();
});
</script>

<style scoped>
.liuru-lange {
  display: flex;
  flex-direction: column;
}

.shangpin-biaodan :deep(.el-form-item) {
  margin-bottom: 18px;
}

.suyuan-tishi {
  margin-left: 16px;
  font-size: 12px;
  color: var(--sy-cizi);
}

.suyuan-tishi strong {
  color: var(--sy-zhuzi);
}

.upload-icon {
  font-size: 48px;
  color: var(--sy-cizi);
}

.danzheng-zhuangtai {
  margin-top: 14px;
}

.danzheng-xiangqing {
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 13px;
  margin-top: 6px;
}

.sy-xiaoxiao {
  font-size: 12px;
  color: var(--sy-cizi);
}
</style>
