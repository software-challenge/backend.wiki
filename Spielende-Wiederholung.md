```
<object-stream>
  <state turn="51" startPlayer="RED" currentPlayer="RED" currentMoveType="RUN">
    <red displayName="Spieler 1" color="RED" points="43" fields="25"/>
    <blue displayName="Spieler 2" color="BLUE" points="41" fields="24"/>
    <board>
      <fields>
        <field-array>
          <field fish="2"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="1"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="2"/>
        </field-array>
        <field-array>
          <field fish="3"/>
          <field fish="1"/>
          <field fish="0"/>
          <field fish="1"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="2"/>
          <field fish="0"/>
        </field-array>
        <field-array>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
        </field-array>
        <field-array>
          <field fish="0"/>
          <field fish="1"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="1">
            <penguin owner="BLUE"/>
          </field>
          <field fish="3">
            <penguin owner="BLUE"/>
          </field>
          <field fish="1">
            <penguin owner="RED"/>
          </field>
          <field fish="2">
            <penguin owner="RED"/>
          </field>
        </field-array>
        <field-array>
          <field fish="1"/>
          <field fish="0"/>
          <field fish="1">
            <penguin owner="RED"/>
          </field>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
        </field-array>
        <field-array>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="1"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="2">
            <penguin owner="BLUE"/>
          </field>
        </field-array>
        <field-array>
          <field fish="2">
            <penguin owner="BLUE"/>
          </field>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
        </field-array>
        <field-array>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="0"/>
          <field fish="1">
            <penguin owner="RED"/>
          </field>
          <field fish="0"/>
          <field fish="1"/>
        </field-array>
      </fields>
    </board>
    <lastMove class="RunMove" fromX="4" fromY="4" toX="3" toY="4"/>
    <condition>
      <winner>RED</winner>
      <reason>Das Spiel ist vorzeitig zu Ende.
 Beide Spieler sind Zugunfähig.Sieg nach Punkten.</reason>
    </condition>
  </state>
  <result>
    <definition>
      <fragment name="Siegpunkte">
        <aggregation>SUM</aggregation>
        <relevantForRanking>false</relevantForRanking>
      </fragment>
      <fragment name="Fische">
        <aggregation>SUM</aggregation>
        <relevantForRanking>true</relevantForRanking>
      </fragment>
      <fragment name="Eisschollen">
        <aggregation>SUM</aggregation>
        <relevantForRanking>true</relevantForRanking>
      </fragment>
    </definition>
    <score cause="REGULAR">
      <part>2</part>
      <part>43</part>
      <part>25</part>
    </score>
    <score cause="REGULAR">
      <part>0</part>
      <part>41</part>
      <part>24</part>
    </score>
    <winner class="player" displayName="Spieler 1" color="RED" points="43" fields="25"/>
  </result>
</object-stream>
```