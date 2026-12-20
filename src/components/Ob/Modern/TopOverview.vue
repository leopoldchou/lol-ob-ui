<template>
  <div class="comp-content">
    <div class="top-teams-overview">
      <div class="overview-team team-order">
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/baron.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamOrder.baron }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/riftherald.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamOrder.herald }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/grub.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamOrder.grub }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/inhibitor.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamOrder.inhib }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/turret.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamOrder.turret }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/gold.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamOrder.gold }}</div>
        </div>
      </div>
      <div class="overview-middle">
        <div class="middle-score">
          {{ topOverviewData.teamOrder.score }}
          vs
          {{ topOverviewData.teamChaos.score }}
        </div>
        <div class="middle-time">{{ topOverviewData.gameTime }}</div>
      </div>
      <div class="overview-team team-chaos">
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/baron.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamChaos.baron }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/riftherald.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamChaos.herald }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/grub.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamChaos.grub }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/inhibitor.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamChaos.inhib }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/turret.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamChaos.turret }}</div>
        </div>
        <div class="team-data">
          <img class="data-icon" src="@/assets/images/icons/top_overview/gold.png" alt=""/>
          <div class="data-value">{{ topOverviewData.teamChaos.gold }}</div>
        </div>
      </div>
    </div>
    <div class="top-dragons-overview">
      <div class="dragon-slots team-order">
        <div v-for="(icon, index) in orderDragons" :key="index" class="dragon-icon-slot">
          <img v-if="icon" class="dragon-icon" :src="icon" alt="">
        </div>
      </div>
      <div class="dragon-icon-middle"></div>
      <div class="dragon-slots team-chaos">
        <div v-for="(icon, index) in chaosDragons" :key="index" class="dragon-icon-slot">
          <img v-if="icon" class="dragon-icon" :src="icon" alt="">
        </div>
      </div>
    </div>
  </div>
</template>

<script>
const dragonIcons = {
  Chemtech: require("@/assets/images/icons/top_overview/dragon_Chemtech.png"),
  Cloud: require("@/assets/images/icons/top_overview/dragon_Cloud.png"),
  Earth: require("@/assets/images/icons/top_overview/dragon_Earth.png"),
  Hextech: require("@/assets/images/icons/top_overview/dragon_Hextech.png"),
  Infernal: require("@/assets/images/icons/top_overview/dragon_Infernal.png"),
  Ocean: require("@/assets/images/icons/top_overview/dragon_Ocean.png"),
};

export default {
  name: "TopOverview",
  props: {
    topOverviewData: {
      type: Object,
      default: () => {
        return {
          gameTime: "00:00",
          teamOrder: { score: 0, gold: 0, turret: 0, inhib: 0, baron: 0, herald: 0, grub: 0, dragon: [], },
          teamChaos: { score: 0, gold: 0, turret: 0, inhib: 0, baron: 0, herald: 0, grub: 0, dragon: [], },
        }
      }
    }
  },
  computed: {
    orderDragons() {
      return this.gen_dragon_slots(this.topOverviewData.teamOrder.dragon);
    },
    chaosDragons() {
      return this.gen_dragon_slots(this.topOverviewData.teamChaos.dragon);
    },
  },
  methods: {
    gen_dragon_slots(events) {
      const slots = Array(4).fill(null);
      let filledSlots = 0;
      for (const { DragonType } of events) {
        const icon = dragonIcons[DragonType];
        if (!icon) continue;
        slots[filledSlots++] = icon;
        if (filledSlots === slots.length) break;
      }
      return slots;
    },
  },
}
</script>

<style scoped lang="scss">
.comp-content {}

.top-teams-overview {
  width: 1400px;
  height: 64px;
  padding: 6px;
  border-radius: 12px;
  overflow: hidden;
  background: linear-gradient(to bottom, #012, #0129);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.overview-team {
  height: 100%;
  padding: 0 16px;
  display: flex;
  align-items: center;
  column-gap: 24px;
  border-radius: 8px;
  overflow: hidden;

  &.team-order {
    background: linear-gradient(to left, #49b, #49b7);
  }
  &.team-chaos {
    background: linear-gradient(to right, #b34, #b347);
    flex-direction: row-reverse;
  }
}
.team-data {
  display: flex;
  column-gap: 8px;
}
.data-icon {
  width: 28px;
  height: 28px;
}
.data-value {
  font-size: 28px;
  line-height: 28px;
}

.overview-middle {
  width: 160px;
}
.middle-score {
  text-align: center;
  font-size: 32px;
  line-height: 1em;
  margin-bottom: 4px;
}
.middle-time {
  text-align: center;
  font-size: 16px;
  line-height: 1em;
  padding-bottom: 2px;  /* Beaufort 字体行高有问题，上面会有空白区域，手动补一下 */
}

.top-dragons-overview {
  width: 320px;
  height: 36px;
  padding: 4px;
  margin: 8px auto 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: relative;
}
.dragon-slots {
  display: flex;
  column-gap: 4px;

  &.team-chaos {
    flex-direction: row-reverse;
  }
}
.dragon-icon-slot {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  overflow: hidden;
}
.team-order .dragon-icon-slot {
  background-color: #49b3;
}
.team-chaos .dragon-icon-slot {
  background-color: #b343;
}
.dragon-icon {
  width: 100%;
  height: 100%;
}
.dragon-icon-middle {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: url("@/assets/images/icons/top_overview/dragon.png") no-repeat center center;
  background-size: contain;
}
</style>
