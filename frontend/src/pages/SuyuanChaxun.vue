<template>
  <section class="sy-yemian">
    <header class="sy-yemiantoubu sy-jianju-xia">
      <div>
        <h1 class="sy-yemianbiaoti">扫码溯源与验真</h1>
        <p class="sy-fubiaoti">输入溯源码查看完整跨境流转时间轴，或上传单证原件与链上指纹对比验真</p>
      </div>
    </header>

    <!-- 溯源码查询 -->
    <div class="sy-kapian sy-jianju-xia">
      <div class="sy-mokuaitoubu">
        <div class="sy-mokuaibiaoti">溯源码查询</div>
        <div class="sy-cizi sy-xiaoxiao">示例：FTP-2026-0001</div>
      </div>
      <div class="chaxun-bar sy-jianju-shang">
        <el-input
          v-model="suyuanMa"
          placeholder="输入商品溯源码"
          clearable
          size="large"
          class="chaxun-shuru"
          @keyup.enter="chaxunSuyuan"
        >
          <template #prepend>
            <el-icon><Search /></el-icon>
          </template>
        </el-input>
        <el-button type="primary" size="large" :loading="zaiChaxun" @click="chaxunSuyuan">
          查询时间轴
        </el-button>
      </div>
    </div>

    <!-- 时间轴结果 -->
    <template v-if="chaJieguo">
      <!-- 商品基础信息 & 链状态 -->
      <div class="xinxi-hudong sy-jianju-xia">
        <div class="sy-kapian xinxi-kapian">
          <div class="sy-mokuaibiaoti">商品档案</div>
          <div class="xinxi-neirong sy-jianju-shang">
            <div class="xinxi-xing"><span>溯源码</span><span class="sy-dengkuan">{{ chaJieguo.suyuanMa }}</span></div>
            <div class="xinxi-xing"><span>商品</span><span>{{ chaJieguo.shangpinXinxi.shangpinMingcheng }}</span></div>
            <div class="xinxi-xing"><span>编码</span><span class="sy-dengkuan">{{ chaJieguo.shangpinXinxi.shangpinBianma || '-' }}</span></div>
            <div class="xinxi-xing"><span>产国</span><span>{{ chaJieguo.shangpinXinxi.yuanchandi || '-' }}</span></div>
            <div class="xinxi-xing"><span>规格</span><span>{{ chaJieguo.shangpinXinxi.guige || '-' }}</span></div>
            <div class="xinxi-xing"><span>批次</span><span>{{ chaJieguo.shangpinXinxi.piciHao || '-' }}</span></div>
          </div>
        </div>
        <div class="sy-kapian xinxi-kapian">
          <div class="sy-mokuaibiaoti">链上状态</div>
          <div class="xinxi-neirong sy-jianju-shang">
            <div class="xinxi-xing">
              <span>账本校验</span>
              <el-tag :type="chaJieguo.lianZhuangtai.lianYouxiao ? 'success' : 'danger'" effect="plain">
                {{ chaJieguo.lianZhuangtai.lianYouxiao ? '通过' : '异常' }}
              </el-tag>
            </div>
            <div class="xinxi-xing"><span>来源节点</span><span>{{ chaJieguo.lianZhuangtai.laiyuanMingcheng || '-' }}</span></div>
            <div class="xinxi-xing"><span>链总块数</span><span class="sy-shuzidenkuan">{{ chaJieguo.lianZhuangtai.zongQukuaiShu }}</span></div>
            <div class="xinxi-xing"><span>事件总数</span><span class="sy-shuzidenkuan">{{ chaJieguo.tongji.zongJiluShu }}</span></div>
            <div class="xinxi-xing"><span>单证存证</span><span class="sy-shuzidenkuan">{{ chaJieguo.tongji.danzhengShu }}</span></div>
            <div class="xinxi-xing"><span>有效签名</span><span class="sy-shuzidenkuan">{{ chaJieguo.tongji.yiQianmingShu }} / {{ chaJieguo.tongji.zongJiluShu }}</span></div>
          </div>
        </div>
      </div>

      <!-- 事件时间轴 -->
      <div class="sy-kapian">
        <div class="sy-mokuaitoubu">
          <div class="sy-mokuaibiaoti">流转事件时间轴</div>
          <el-tag type="success" effect="plain" v-if="chaJieguo.shijianzhou.length > 0">
            {{ chaJieguo.shijianzhou.length }} 条 · {{ chaJieguo.tongji.yiQianmingShu }} 条有效签名
          </el-tag>
        </div>
        <el-empty
          v-if="chaJieguo.shijianzhou.length === 0"
          description="链上暂无该溯源码的流转事件"
          class="sy-jianju-shang"
        />
        <el-timeline v-else class="shijian-zhou sy-jianju-shang">
          <el-timeline-item
            v-for="(item, idx) in chaJieguo.shijianzhou"
            :key="item.qukuaiSuoyin + '-' + idx"
            :timestamp="syGeshihuaShijian(item.shijianchuo)"
            :type="item.qianmingYouxiao ? 'success' : (item.youQianming ? 'danger' : 'info')"
            :hollow="!item.qianmingYouxiao && item.youQianming"
          >
            <div class="shijian-toubu">
              <div class="shijian-huanjie">
                <el-tag
                  size="small"
                  :type="item.qianmingYouxiao ? 'success' : (item.youQianming ? 'danger' : 'info')"
                  effect="light"
                >
                  {{ item.huanjieMingcheng }}
                </el-tag>
                <span class="shijian-role">{{ item.jueseMingcheng }}</span>
              </div>
              <div class="shijian-qukuai sy-dengkuan sy-shuzidenkuan">
                区块 #{{ item.qukuaiSuoyin }}
                <span class="sy-duan-haxi"> · {{ syDuanHaxi(item.qukuaiHash) }}</span>
              </div>
            </div>
            <div class="shijian-xiangqing">
              <div><strong>地点：</strong>{{ item.didian || '-' }}</div>
              <div v-if="item.beizhu"><strong>备注：</strong>{{ item.beizhu }}</div>
              <div v-if="item.danzhengHash" class="danzheng-xiangqing sy-dengkuan">
                <strong>单证：</strong>{{ item.danzhengMingcheng || '-' }}
                <div>SHA-256：{{ item.danzhengHash }}</div>
              </div>
              <div class="qianming-zhuangtai sy-dengkuan">
                签名状态：
                <span :class="item.qianmingYouxiao ? 'sy-qianming-tongguo' : 'sy-qianming-shibai'">
                  {{ item.qianmingShuoming }}
                </span>
              </div>
            </div>
          </el-timeline-item>
        </el-timeline>
      </div>
    </template>

    <el-empty
      v-else-if="yiChaxunDanKong"
      description="未找到该溯源码对应的商品档案或上链记录"
      class="sy-jianju-xia"
    />

    <!-- 单证验真 -->
    <div class="sy-kapian sy-jianju-shang">
      <div class="sy-mokuaitoubu">
        <div class="sy-mokuaibiaoti">单证原件验真</div>
        <span class="sy-cizi sy-xiaoxiao">上传待验真文件，后端重算 SHA-256 与链上存证指纹对比</span>
      </div>
      <div class="yanzheng-lange sy-jianju-shang">
        <el-upload
          :auto-upload="false"
          :show-file-list="true"
          :limit="1"
          :file-list="yanzhengWenjianLie"
          :on-change="chuliYanxuan"
          :on-remove="qingkongYanzheng"
          drag
        >
          <el-icon class="el-icon--upload upload-icon"><UploadFilled /></el-icon>
          <div class="el-upload__text">拖拽或 <em>点击选择</em> 待验真的单证原件</div>
          <template #tip>
            <div class="el-upload__tip">系统仅用于指纹比对，不会将待验真文件保存到服务器</div>
          </template>
        </el-upload>
        <el-input
          v-model="yanzhengSuyuanMa"
          placeholder="可选：限定溯源码范围，避免全链扫描"
          clearable
          class="yanzheng-suyuan"
        />
        <el-button type="primary" :loading="zaiYanxuan" @click="zhixingYanxuan">
          提交验真
        </el-button>
      </div>

      <div v-if="yanzhengJieguo" class="yanzheng-jieguo sy-jianju-shang">
        <el-alert
          :type="
            yanzhengJieguo.heyanTongguo
              ? 'success'
              : yanzhengJieguo.zhuangtai === 'lian_yichang'
                ? 'warning'
                : 'error'
          "
          :title="yanzhengJieguo.xiaoxi"
          :closable="false"
          show-icon
        >
          <template #default>
            <div class="yanzheng-xiangqing">
              <div><strong>文件：</strong>{{ yanzhengJieguo.shangchuanWenjianming }}</div>
              <div><strong>本次指纹：</strong><span class="sy-dengkuan">{{ yanzhengJieguo.shangchuanHash }}</span></div>
              <div><strong>链状态：</strong>{{ yanzhengJieguo.lianYouxiao ? '正常' : '异常' }}</div>
              <template v-if="yanzhengJieguo.pipeiJilu?.length">
                <div class="sy-jianju-shang"><strong>命中存证记录：</strong></div>
                <el-table :data="yanzhengJieguo.pipeiJilu" size="small" stripe style="width: 100%">
                  <el-table-column prop="suyuanMa" label="溯源码" />
                  <el-table-column prop="shangpinMingcheng" label="商品" />
                  <el-table-column prop="huanjieMingcheng" label="环节" />
                  <el-table-column prop="caozuoJuese" label="角色" />
                  <el-table-column label="上链时间">
                    <template #default="{ row }">{{ syGeshihuaShijian(row.shijianchuo) }}</template>
                  </el-table-column>
                </el-table>
              </template>
              <template v-else-if="yanzhengJieguo.lianshangDanzhengLiebiao?.length">
                <div class="sy-jianju-shang"><strong>链上该溯源码的存证指纹（均不匹配）：</strong></div>
                <el-table :data="yanzhengJieguo.lianshangDanzhengLiebiao" size="small" stripe style="width: 100%">
                  <el-table-column prop="suyuanMa" label="溯源码" />
                  <el-table-column prop="huanjieMingcheng" label="环节" />
                  <el-table-column prop="caozuoJuese" label="角色" />
                  <el-table-column label="SHA-256">
                    <template #default="{ row }">
                      <span class="sy-dengkuan sy-duan-haxi">{{ row.danzhengHash }}</span>
                    </template>
                  </el-table-column>
                </el-table>
              </template>
            </div>
          </template>
        </el-alert>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';
import { ElMessage } from 'element-plus';
import { Search, UploadFilled } from '@element-plus/icons-vue';
import { chaxunSuyuanShijianzhou } from '../api/suyuanApi.js';
import { heyanDanzhengWenjian } from '../api/danzhengApi.js';
import { syDuanHaxi, syGeshihuaShijian } from '../gongju/syGeshihua.js';

// ========== 溯源码查询 ==========
const suyuanMa = ref('');
const zaiChaxun = ref(false);
const chaJieguo = ref(null);
const yiChaxunDanKong = ref(false);

async function chaxunSuyuan() {
  const ma = suyuanMa.value.trim();
  if (!ma) {
    ElMessage.warning('请输入溯源码');
    return;
  }
  zaiChaxun.value = true;
  yiChaxunDanKong.value = false;
  chaJieguo.value = null;
  try {
    chaJieguo.value = await chaxunSuyuanShijianzhou(ma);
  } catch (err) {
    if (err.message?.includes('404') || err.message?.includes('未找到')) {
      yiChaxunDanKong.value = true;
    } else {
      ElMessage.error(err.message || '查询失败');
    }
  } finally {
    zaiChaxun.value = false;
  }
}

// ========== 单证验真 ==========
const yanzhengWenjian = ref(null);
const yanzhengWenjianLie = ref([]);
const yanzhengSuyuanMa = ref('');
const zaiYanxuan = ref(false);
const yanzhengJieguo = ref(null);

function chuliYanxuan(file) {
  yanzhengWenjian.value = file?.raw || null;
  yanzhengJieguo.value = null;
}

function qingkongYanzheng() {
  yanzhengWenjian.value = null;
  yanzhengJieguo.value = null;
}

async function zhixingYanxuan() {
  if (!yanzhengWenjian.value) {
    ElMessage.warning('请先选择待验真文件');
    return;
  }
  zaiYanxuan.value = true;
  yanzhengJieguo.value = null;
  try {
    yanzhengJieguo.value = await heyanDanzhengWenjian(yanzhengWenjian.value, yanzhengSuyuanMa.value);
  } catch (err) {
    ElMessage.error(err.message || '验真请求失败');
  } finally {
    zaiYanxuan.value = false;
  }
}
</script>

<style scoped>
.chaxun-bar {
  display: flex;
  gap: 12px;
  align-items: stretch;
}

.chaxun-shuru {
  flex: 1;
}

@media (max-width: 680px) {
  .chaxun-bar {
    flex-direction: column;
  }
}

.xinxi-hudong {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

@media (max-width: 1000px) {
  .xinxi-hudong {
    grid-template-columns: 1fr;
  }
}

.xinxi-kapian {
  padding: 18px;
}

.xinxi-neirong {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.xinxi-xing {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  font-size: 13px;
}

.xinxi-xing > span:first-child {
  color: var(--sy-cizi);
  flex-shrink: 0;
}

.xinxi-xing > span:last-child {
  color: var(--sy-zhuzi);
  text-align: right;
  word-break: break-all;
}

.shijian-zhou {
  padding: 8px 12px 0;
}

.shijian-toubu {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.shijian-huanjie {
  display: flex;
  align-items: center;
  gap: 10px;
}

.shijian-role {
  font-size: 13px;
  font-weight: 500;
  color: var(--sy-zhuzi);
}

.shijian-qukuai {
  font-size: 12px;
  color: var(--sy-cizi);
}

.shijian-xiangqing {
  margin-top: 8px;
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 13px;
  color: var(--sy-cizi);
}

.danzheng-xiangqing {
  padding: 6px 10px;
  margin-top: 4px;
  border-radius: 8px;
  background: rgba(60, 60, 67, 0.04);
  font-size: 12px;
  color: var(--sy-zhuzi);
}

.qianming-zhuangtai {
  margin-top: 4px;
  font-size: 12px;
}

.sy-qianming-tongguo {
  color: #1d9b3a;
}

.sy-qianming-shibai {
  color: #d23832;
}

.yanzheng-lange {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.upload-icon {
  font-size: 48px;
  color: var(--sy-cizi);
}

.yanzheng-suyuan {
  max-width: 400px;
}

.yanzheng-jieguo {
  margin-top: 12px;
}

.yanzheng-xiangqing {
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 13px;
  margin-top: 6px;
}

.sy-xiaoxiao {
  font-size: 12px;
  color: var(--sy-cizi);
}

.sy-duan-haxi {
  font-size: 12px;
}
</style>
