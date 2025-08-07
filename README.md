import streamlit as st
import pandas as pd
import altair as alt

# CSV 파일 불러오기
@st.cache_data
def load_data():
    df = pd.read_csv("countriesMBTI_16types.csv")
    return df

# 데이터 로드
df = load_data()

# 국가 리스트 추출
countries = df['Country'].unique()
selected_country = st.selectbox("국가를 선택하세요 🌍", countries)

# 선택한 국가의 데이터 추출
country_data = df[df['Country'] == selected_country].iloc[:, 1:].T.reset_index()
country_data.columns = ['MBTI', 'Percentage']
country_data['Percentage'] = country_data['Percentage'].astype(float)
top10 = country_data.sort_values(by='Percentage', ascending=False).head(10)

# 제목
st.title(f"📊 {selected_country}의 MBTI Top 10 유형")

# Altair 바 차트
chart = alt.Chart(top10).mark_bar().encode(
    x=alt.X('MBTI', sort='-y', title='MBTI 유형'),
    y=alt.Y('Percentage', title='비율 (%)'),
    color=alt.Color('MBTI', legend=None)
).properties(
    width=600,
    height=400
)

st.altair_chart(chart, use_container_width=True)
