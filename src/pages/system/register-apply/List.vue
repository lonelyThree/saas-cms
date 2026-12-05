<template>
  <div class="place-wrap register-apply-wrap">
    <el-breadcrumb separator-class="el-icon-arrow-right">
      <el-breadcrumb-item>系统管理</el-breadcrumb-item>
      <el-breadcrumb-item>注册申请</el-breadcrumb-item>
    </el-breadcrumb>
    <el-divider />

    <el-card class="box-card" shadow="never">
      <el-form
        class="form-container"
        inline
        :model="searchParams"
      >
        <el-form-item label="手机号">
          <el-input
            v-model="searchParams.mobile"
            clearable
            class="filter-item"
            placeholder="请输入手机号"
          />
        </el-form-item>
        <el-form-item label="状态">
          <el-select
            v-model="searchParams.status"
            clearable
            placeholder="全部"
          >
            <el-option
              v-for="item in statusOptions"
              :key="item.value"
              :label="item.label"
              :value="item.value"
            />
          </el-select>
        </el-form-item>
        <el-form-item label="更新时间">
          <el-date-picker
            v-model="dateRange"
            type="daterange"
            align="right"
            format="yyyy-MM-dd"
            value-format="timestamp"
            unlink-panels
            range-separator="至"
            start-placeholder="开始日期"
            end-placeholder="结束日期"
          />
        </el-form-item>
        <el-form-item>
          <el-button type="primary" icon="el-icon-search" @click="searchForm">搜索</el-button>
          <el-button @click="resetSearch">重置</el-button>
        </el-form-item>
      </el-form>
    </el-card>

    <el-table
      :data="list"
      border
      fit
      highlight-current-row
      v-loading="loading"
      :style="{ width: '100%', 'margin-top': '15px' }"
    >
        <el-table-column align="center" width="160">
          <template slot="header">
            <span>手机号</span>
            <el-button type="text" size="mini" style="padding: 0 4px;"
              @click="showFullMobile = !showFullMobile">
              {{ showFullMobile ? '隐藏' : '显示' }}
            </el-button>
          </template>
          <template slot-scope="scope">
            {{ showFullMobile ? scope.row.mobile : (scope.row.mobile | mobileMask) }}
          </template>
        </el-table-column>
        <el-table-column label="联系人" prop="contact_name" align="center" width="110" />
        <el-table-column label="公司" prop="company_name" align="center" min-width="180" />
        <el-table-column label="状态" align="center" width="100">
          <template slot-scope="scope">
            <span :class="statusClass(scope.row.status)">{{ statusText(scope.row.status) }}</span>
          </template>
        </el-table-column>
        <el-table-column label="注册IP" prop="reg_ip" align="center" width="130" />
        <el-table-column label="注册步骤" align="center" width="100">
          <template slot-scope="scope">
            {{ stepText(scope.row) }}
          </template>
        </el-table-column>
        <el-table-column label="提交时间" align="center" width="160">
          <template slot-scope="scope">
            <template v-if="scope.row.apply_time">
              {{ scope.row.apply_time * 1000 | dateFormat(3) }}
            </template>
            <template v-else>-</template>
          </template>
        </el-table-column>
        <el-table-column label="更新时间" align="center" width="160">
          <template slot-scope="scope">
            <template v-if="scope.row.update_time">
              {{ scope.row.update_time * 1000 | dateFormat(3) }}
            </template>
            <template v-else>-</template>
          </template>
        </el-table-column>
        <el-table-column label="审核信息" align="center" min-width="180">
          <template slot-scope="scope">
            <template v-if="scope.row.status === 0 || scope.row.status === 1">-</template>
            <template v-else>
              <div>审核人：{{ scope.row.audit_user || '-' }}</div>
              <div v-if="scope.row.audit_time">时间：{{ scope.row.audit_time * 1000 | dateFormat(3) }}</div>
              <div v-if="scope.row.audit_remark">备注：{{ scope.row.audit_remark }}</div>
            </template>
          </template>
        </el-table-column>
        <el-table-column label="操作" align="center" width="160" fixed="right" class-name="operation-cell">
          <template slot-scope="scope">
            <div class="operation-actions">
              <el-button
                v-if="scope.row.status === 1"
                type="text"
                size="mini"
                class="op-btn"
                @click="openAudit(scope.row, true)"
              >通过</el-button>
              <el-button
                v-if="scope.row.status === 1"
                type="text"
                size="mini"
                class="op-btn"
                @click="openAudit(scope.row, false)"
              >拒绝</el-button>
              <el-button
                v-if="isVoidable(scope.row)"
                type="text"
                size="mini"
                class="op-btn op-danger"
                @click="voidApply(scope.row)"
              >作废</el-button>
              <span v-if="scope.row.status !== 1 && !isVoidable(scope.row)">-</span>
            </div>
          </template>
        </el-table-column>
      </el-table>

      <div class="pagination">
        <el-pagination
          @size-change="handleSizeChange"
          @current-change="handleCurrentChange"
          :current-page="searchParams.page"
          :page-sizes="[10, 20, 30]"
          :page-size="searchParams.limit"
          layout="total, sizes, prev, pager, next, jumper"
          :total="total"
        />
      </div>

    <el-dialog
      :title="auditForm.pass ? '通过注册申请' : '拒绝注册申请'"
      :visible.sync="auditDialog"
      width="480px"
      @close="closeAudit"
    >
      <el-form :model="auditForm" :rules="auditRules" label-width="90px" ref="auditForm">
        <el-form-item label="手机号">
          <span>{{ auditRow.mobile }}</span>
        </el-form-item>
        <el-form-item label="联系人">
          <span>{{ auditRow.contact_name }}</span>
        </el-form-item>
        <el-form-item label="公司">
          <span>{{ auditRow.company_name }}</span>
        </el-form-item>
        <el-form-item v-if="auditForm.pass" label="用户角色" prop="type">
          <el-select v-model="auditForm.type" placeholder="请选择角色">
            <el-option
              v-for="item in roleOptions"
              :key="item.value"
              :label="item.label"
              :value="item.value"
            />
          </el-select>
          <div v-if="auditForm.type === 5" class="el-form-item__tip">活动管理员通过后需另行配置活动权限</div>
        </el-form-item>
        <el-form-item v-if="auditForm.pass" label="所属渠道" prop="place_id">
          <el-select v-model="auditForm.place_id" filterable clearable placeholder="请选择渠道">
            <el-option
              v-for="item in placeList"
              :key="item.id"
              :label="item.name"
              :value="item.id"
            />
          </el-select>
        </el-form-item>
        <el-form-item label="备注">
          <el-input
            v-model="auditForm.remark"
            type="textarea"
            :rows="3"
            placeholder="请输入审核备注（选填）"
          />
        </el-form-item>
      </el-form>
      <div slot="footer" class="dialog-footer">
        <el-button @click="closeAudit">取消</el-button>
        <el-button type="primary" :loading="auditLoading" @click="submitAudit">确定</el-button>
      </div>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: 'RegisterApplyList',
  data() {
    return {
      loading: false,
      showFullMobile: false,
      list: [],
      total: 0,
      dateRange: [],
      searchParams: {
        mobile: '',
        status: '',
        page: 1,
        limit: 10,
      },
      statusOptions: [
        { label: '填写中', value: 0 },
        { label: '待审核', value: 1 },
        { label: '已通过', value: 2 },
        { label: '已拒绝', value: 3 },
        { label: '已作废', value: 4 },
      ],
      roleOptions: [
        { label: '渠道管理员', value: 2 },
        { label: '活动管理员', value: 5 },
      ],
      placeList: [],
      auditRules: {
        type: [{ required: true, message: '请选择角色', trigger: 'change' }],
        place_id: [{ required: true, message: '请选择渠道', trigger: 'change' }],
      },
      auditDialog: false,
      auditLoading: false,
      auditRow: {},
      auditForm: {
        id: 0,
        pass: true,
        type: 2,
        place_id: '',
        remark: '',
      },
    }
  },
  created() {
    this.dateRange = this.defaultDateRange()
    this.getList()
    this.getPlaceList()
  },
  methods: {
    defaultDateRange() {
      const now = new Date()
      const end = new Date(now.getFullYear(), now.getMonth(), now.getDate(), 23, 59, 59)
      const start = new Date(end.getTime() - 6 * 24 * 60 * 60 * 1000)
      start.setHours(0, 0, 0, 0)
      return [start.getTime(), end.getTime()]
    },
    statusText(status) {
      const map = { 0: '填写中', 1: '待审核', 2: '已通过', 3: '已拒绝', 4: '已作废' }
      return map[status] || '未知'
    },
    statusClass(status) {
      const map = { 0: 'status-draft', 1: 'status-pending', 2: 'status-passed', 3: 'status-rejected', 4: 'status-void' }
      return map[status] || ''
    },
    stepText(row) {
      const map = { 0: '初始', 1: '已验证手机', 2: '已填信息' }
      return map[row.step] || '-'
    },
    getPlaceList() {
      this.$http.get(API.getAllPlace).then(res => {
        if (res && res.code === 200) {
          this.placeList = res.data || []
        } else {
          this.$message.error((res && res.msg) || '渠道列表加载失败')
        }
      }).catch(() => {
        this.$message.error('渠道列表加载失败')
      })
    },
    getList() {
      this.loading = true
      const params = {
        mobile: this.searchParams.mobile,
        page: this.searchParams.page,
        limit: this.searchParams.limit,
      }
      // status 为空表示"全部"，不传该参数；0=填写中，1/2/3=其他状态
      if (this.searchParams.status !== '') {
        params.status = this.searchParams.status
      }
      if (this.dateRange && this.dateRange.length === 2) {
        params.start_time = Math.floor(this.dateRange[0] / 1000)
        params.end_time = Math.floor(this.dateRange[1] / 1000)
      }
      this.$http.get(API.registerApplyList, params).then(res => {
        this.loading = false
        if (res && res.code === 200) {
          this.list = (res.data && res.data.list) || []
          this.total = (res.data && res.data.total) || 0
        } else {
          this.$message.error((res && res.msg) || '查询失败')
        }
      }).catch(() => {
        this.loading = false
        this.$message.error('查询失败，请稍后重试')
      })
    },
    searchForm() {
      this.searchParams.page = 1
      this.getList()
    },
    resetSearch() {
      this.searchParams.mobile = ''
      this.searchParams.status = ''
      this.searchParams.page = 1
      this.dateRange = this.defaultDateRange()
      this.getList()
    },
    handleSizeChange(val) {
      this.searchParams.limit = val
      this.searchParams.page = 1
      this.getList()
    },
    handleCurrentChange(val) {
      this.searchParams.page = val
      this.getList()
    },
    openAudit(row, pass) {
      this.auditRow = row
      this.auditForm = {
        id: row.id,
        pass: pass,
        type: 2,
        place_id: '',
        remark: '',
      }
      this.$nextTick(() => {
        if (this.$refs.auditForm) this.$refs.auditForm.clearValidate()
      })
      this.auditDialog = true
    },
    closeAudit() {
      this.auditDialog = false
      this.auditLoading = false
    },
    submitAudit() {
      if (this.auditLoading) return
      if (this.auditForm.pass) {
        this.$refs.auditForm.validate(valid => {
          if (valid) this.doAudit()
        })
        return
      }
      this.doAudit()
    },
    doAudit() {
      this.auditLoading = true
      this.$http.post(API.registerApplyAudit, {
        id: this.auditForm.id,
        pass: this.auditForm.pass,
        type: this.auditForm.pass ? this.auditForm.type : 0,
        place_id: this.auditForm.pass ? this.auditForm.place_id : 0,
        remark: this.auditForm.remark,
      }).then(res => {
        this.auditLoading = false
        if (res && res.code === 200) {
          this.$message.success(this.auditForm.pass ? '已通过' : '已拒绝')
          this.closeAudit()
          this.getList()
        } else {
          this.$message.error((res && res.msg) || '审核失败')
        }
      }).catch(() => {
        this.auditLoading = false
        this.$message.error('审核失败，请稍后重试')
      })
    },
    isVoidable(row) {
      return !!row.voidable
    },
    voidApply(row) {
      this.$confirm(
        `确认作废手机号 ${row.mobile} 的${row.status === 2 ? '已通过' : '待审核'}申请吗？作废后该手机号可重新注册。`,
        '作废确认',
        { type: 'warning' }
      ).then(() => {
        this.$http.post(API.registerApplyVoid, { id: row.id }).then(res => {
          if (res && res.code === 200) {
            this.$message.success('已作废')
            this.getList()
          } else {
            this.$message.error((res && res.msg) || '作废失败')
          }
        }).catch(() => {
          this.$message.error('作废失败，请稍后重试')
        })
      }).catch(() => {})
    },
  },
}
</script>

<style scoped lang="scss">
.register-apply-wrap {
  .status-draft {
    color: #909399;
  }
  .status-pending {
    color: #e6a23c;
  }
  .status-passed {
    color: #67c23a;
  }
  .status-rejected {
    color: #f56c6c;
  }
  .status-void {
    color: #909399;
  }
}
</style>
